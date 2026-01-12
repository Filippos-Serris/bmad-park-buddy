# BMAD Parking - Backend Architecture & Implementation Guide

**Version:** 1.0  
**Date:** January 12, 2026  
**Status:** Finalized

---

## Executive Summary

This document defines the architectural patterns and implementation standards for the BMAD Parking ASP.NET Core backend. All decisions are made to balance **MVP speed** with **production quality** and **maintainability**.

**Key Architectural Decisions:**
- **Pattern:** Vertical Slice Architecture
- **Domain Model:** Domain-Driven Design (DDD) - Lightweight
- **Data Access:** Entity Framework Core + Repository Pattern + Unit of Work
- **Use Cases:** MediatR CQRS for command/query separation
- **Concurrency:** Optimistic Locking + Database Constraints
- **Real-Time:** SignalR with Groups
- **Validation:** FluentValidation + Domain Validation
- **API Response:** Standardized Envelope
- **Logging & Monitoring:** Serilog with structured logs
- **Authorization:** Policy-based access control

---

## 1. Vertical Slice Architecture

### Folder Structure

```
BMAD.Backend/
├── src/
│   ├── BMAD.API/                    # API layer (controllers, middleware)
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── Hubs/                    # SignalR hubs
│   │   └── Program.cs
│   │
│   ├── BMAD.Domain/                 # Domain layer (entities, value objects, interfaces)
│   │   ├── Entities/
│   │   │   ├── Booking.cs
│   │   │   ├── Facility.cs
│   │   │   ├── User.cs
│   │   │   ├── Vehicle.cs
│   │   │   └── Transaction.cs
│   │   ├── ValueObjects/
│   │   │   ├── BookingStatus.cs
│   │   │   ├── Money.cs
│   │   │   └── ReservationTimer.cs
│   │   └── Exceptions/
│   │       ├── DomainException.cs
│   │       ├── BookingException.cs
│   │       └── SettlementException.cs
│   │
│   ├── BMAD.Application/            # Application layer (use cases, services)
│   │   ├── Features/
│   │   │   ├── Booking/
│   │   │   │   ├── Commands/
│   │   │   │   │   ├── CreateBookingCommand.cs
│   │   │   │   │   ├── CreateBookingCommandHandler.cs
│   │   │   │   │   ├── CancelBookingCommand.cs
│   │   │   │   │   └── CancelBookingCommandHandler.cs
│   │   │   │   ├── Queries/
│   │   │   │   │   ├── GetActiveBookingQuery.cs
│   │   │   │   │   └── GetActiveBookingQueryHandler.cs
│   │   │   │   ├── DTOs/
│   │   │   │   │   └── BookingDto.cs
│   │   │   │   └── Validators/
│   │   │   │       └── CreateBookingValidator.cs
│   │   │   │
│   │   │   ├── Facility/
│   │   │   │   ├── Commands/
│   │   │   │   ├── Queries/
│   │   │   │   ├── DTOs/
│   │   │   │   └── Validators/
│   │   │   │
│   │   │   ├── Settlement/
│   │   │   │   ├── Commands/
│   │   │   │   ├── Queries/
│   │   │   │   ├── DTOs/
│   │   │   │   └── Validators/
│   │   │   │
│   │   │   └── (other features)
│   │   │
│   │   ├── Services/
│   │   │   ├── ISignalRService.cs
│   │   │   ├── SignalRService.cs
│   │   │   ├── IEmailService.cs
│   │   │   └── EmailService.cs
│   │   │
│   │   ├── Common/
│   │   │   ├── PipelineBehaviors/
│   │   │   │   ├── ValidationBehavior.cs
│   │   │   │   └── LoggingBehavior.cs
│   │   │   └── Responses/
│   │   │       ├── Result.cs
│   │   │       └── Result<T>.cs
│   │   │
│   │   └── MappingProfiles/
│   │       └── MappingProfile.cs    # AutoMapper profiles
│   │
│   ├── BMAD.Infrastructure/         # Infrastructure layer (DB, external services)
│   │   ├── Persistence/
│   │   │   ├── ParkingDbContext.cs
│   │   │   ├── Repositories/
│   │   │   │   ├── IRepository.cs
│   │   │   │   ├── Repository.cs
│   │   │   │   ├── IBookingRepository.cs
│   │   │   │   ├── BookingRepository.cs
│   │   │   │   ├── IFacilityRepository.cs
│   │   │   │   └── FacilityRepository.cs
│   │   │   ├── UnitOfWork/
│   │   │   │   ├── IUnitOfWork.cs
│   │   │   │   └── UnitOfWork.cs
│   │   │   └── Migrations/
│   │   │       └── (EF migrations)
│   │   │
│   │   ├── ExternalServices/
│   │   │   ├── Email/
│   │   │   │   ├── SendGridEmailService.cs
│   │   │   │   └── IEmailService.cs
│   │   │   └── Payment/
│   │   │       ├── StripePaymentService.cs (future)
│   │   │       └── IPaymentService.cs
│   │   │
│   │   └── ServiceCollectionExtensions.cs
│   │
│   └── BMAD.Tests/                  # Test layer
│       ├── Unit/
│       │   ├── Domain/
│       │   │   ├── BookingTests.cs
│       │   │   └── FacilityTests.cs
│       │   └── Application/
│       │       ├── CreateBookingHandlerTests.cs
│       │       └── SettlementHandlerTests.cs
│       ├── Integration/
│       │   └── BookingIntegrationTests.cs
│       └── Fixtures/
│           └── TestDataBuilder.cs
│
├── BMAD.Backend.sln
├── docker-compose.yml
├── Dockerfile
└── README.md
```

### Naming Conventions

**Commands (Write Operations):**
- `CreateBookingCommand` - Creates a booking
- `CancelBookingCommand` - Cancels a booking
- `ConfirmArrivalCommand` - Confirms driver arrival
- Handler: `CreateBookingCommandHandler : IRequestHandler<CreateBookingCommand, BookingDto>`

**Queries (Read Operations):**
- `GetActiveBookingQuery` - Retrieves active booking for user
- `GetFacilityDetailsQuery` - Gets facility info
- Handler: `GetActiveBookingQueryHandler : IRequestHandler<GetActiveBookingQuery, BookingDto>`

**Repositories:**
- `IRepository<T>` - Generic repository interface
- `IBookingRepository : IRepository<Booking>` - Booking-specific queries
- `IFacilityRepository : IRepository<Facility>` - Facility-specific queries

**Services:**
- `ISignalRService` - Real-time notifications
- `IEmailService` - Email sending
- `ISettlementService` - Settlement logic (complex business logic)

---

## 2. Domain-Driven Design (DDD) - Lightweight

### Domain Entities

Entities contain core business logic. They represent the "why" and "how" of the domain.

```csharp
// BMAD.Domain/Entities/Booking.cs
public class Booking
{
    public Guid Id { get; private set; }
    public Guid DriverId { get; private set; }
    public Guid VehicleId { get; private set; }
    public Guid FacilityId { get; private set; }
    public BookingStatus Status { get; private set; }
    public DateTime ReservedAt { get; private set; }
    public DateTime ExpiresAt { get; private set; }
    public DateTime? ArrivedAt { get; private set; }
    public DateTime? DepartedAt { get; private set; }
    
    // Constructors (protected for EF, private factory methods for domain logic)
    private Booking() { }
    
    public static Booking CreateReservation(Guid driverId, Guid vehicleId, Guid facilityId, TimeSpan duration)
    {
        if (driverId == Guid.Empty) throw new BookingException("Driver required");
        if (vehicleId == Guid.Empty) throw new BookingException("Vehicle required");
        if (facilityId == Guid.Empty) throw new BookingException("Facility required");
        if (duration <= TimeSpan.Zero) throw new BookingException("Duration must be positive");
        
        return new Booking
        {
            Id = Guid.NewGuid(),
            DriverId = driverId,
            VehicleId = vehicleId,
            FacilityId = facilityId,
            Status = BookingStatus.Reserved,
            ReservedAt = DateTime.UtcNow,
            ExpiresAt = DateTime.UtcNow.Add(duration)
        };
    }
    
    // Domain Logic
    public bool CanCancel()
    {
        var minutesRemaining = (ExpiresAt - DateTime.UtcNow).TotalMinutes;
        return Status == BookingStatus.Reserved && minutesRemaining >= 15;
    }
    
    public void Cancel()
    {
        if (!CanCancel())
            throw new BookingException("Cannot cancel booking (less than 15 minutes remaining)");
        
        Status = BookingStatus.Cancelled;
    }
    
    public void ConfirmArrival()
    {
        if (Status != BookingStatus.Reserved)
            throw new BookingException("Only reserved bookings can be confirmed");
        
        Status = BookingStatus.Arrived;
        ArrivedAt = DateTime.UtcNow;
    }
    
    public void ConfirmDeparture()
    {
        if (Status != BookingStatus.Arrived)
            throw new BookingException("Only arrived bookings can depart");
        
        Status = BookingStatus.Departed;
        DepartedAt = DateTime.UtcNow;
    }
    
    public bool IsNoShow => Status == BookingStatus.Reserved && DateTime.UtcNow > ExpiresAt;
    
    public bool IsExpired => DateTime.UtcNow > ExpiresAt;
}
```

### Value Objects

Value objects represent concepts with business meaning but no identity.

```csharp
// BMAD.Domain/ValueObjects/BookingStatus.cs
public enum BookingStatus
{
    Reserved = 1,      // Booking confirmed, awaiting arrival
    Arrived = 2,       // Driver confirmed arrival
    Departed = 3,      // Driver left facility
    Cancelled = 4,     // User cancelled
    NoShow = 5         // Timer expired without confirmation
}

// BMAD.Domain/ValueObjects/Money.cs
public class Money : IEquatable<Money>
{
    public decimal Amount { get; }
    public string Currency { get; }
    
    public Money(decimal amount, string currency = "USD")
    {
        if (amount < 0) throw new ArgumentException("Amount cannot be negative");
        Amount = amount;
        Currency = currency;
    }
    
    public static Money operator +(Money left, Money right)
    {
        if (left.Currency != right.Currency)
            throw new InvalidOperationException("Cannot add money in different currencies");
        return new Money(left.Amount + right.Amount, left.Currency);
    }
    
    public bool Equals(Money other) => other != null && Amount == other.Amount && Currency == other.Currency;
    public override bool Equals(object obj) => Equals(obj as Money);
    public override int GetHashCode() => HashCode.Combine(Amount, Currency);
}
```

### Domain Exceptions

Custom exceptions for domain violations.

```csharp
// BMAD.Domain/Exceptions/DomainException.cs
public class DomainException : Exception
{
    public string Code { get; }
    
    public DomainException(string message, string code = "DOMAIN_ERROR") : base(message)
    {
        Code = code;
    }
}

// BMAD.Domain/Exceptions/BookingException.cs
public class BookingException : DomainException
{
    public BookingException(string message, string code = "BOOKING_ERROR") 
        : base(message, code) { }
}
```

---

## 3. Entity Framework Core + Repository Pattern + Unit of Work

### Generic Repository

```csharp
// BMAD.Infrastructure/Persistence/Repositories/IRepository.cs
public interface IRepository<T> where T : class
{
    Task<T> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task<IEnumerable<T>> GetAllAsync(CancellationToken ct = default);
    Task<IEnumerable<T>> FindAsync(Expression<Func<T, bool>> predicate, CancellationToken ct = default);
    Task AddAsync(T entity, CancellationToken ct = default);
    void Update(T entity);
    void Delete(T entity);
    Task<int> CountAsync(Expression<Func<T, bool>> predicate, CancellationToken ct = default);
}

// BMAD.Infrastructure/Persistence/Repositories/Repository.cs
public class Repository<T> : IRepository<T> where T : class
{
    private readonly ParkingDbContext _context;
    
    public Repository(ParkingDbContext context)
    {
        _context = context;
    }
    
    public async Task<T> GetByIdAsync(Guid id, CancellationToken ct = default)
        => await _context.Set<T>().FindAsync(new object[] { id }, cancellationToken: ct);
    
    public async Task<IEnumerable<T>> GetAllAsync(CancellationToken ct = default)
        => await _context.Set<T>().ToListAsync(ct);
    
    public async Task<IEnumerable<T>> FindAsync(Expression<Func<T, bool>> predicate, CancellationToken ct = default)
        => await _context.Set<T>().Where(predicate).ToListAsync(ct);
    
    public async Task AddAsync(T entity, CancellationToken ct = default)
    {
        await _context.Set<T>().AddAsync(entity, ct);
    }
    
    public void Update(T entity)
    {
        _context.Set<T>().Update(entity);
    }
    
    public void Delete(T entity)
    {
        _context.Set<T>().Remove(entity);
    }
    
    public async Task<int> CountAsync(Expression<Func<T, bool>> predicate, CancellationToken ct = default)
        => await _context.Set<T>().CountAsync(predicate, ct);
}
```

### Specialized Repositories

```csharp
// BMAD.Infrastructure/Persistence/Repositories/IBookingRepository.cs
public interface IBookingRepository : IRepository<Booking>
{
    Task<Booking> GetActiveByUserAndVehicleAsync(Guid userId, Guid vehicleId, CancellationToken ct = default);
    Task<IEnumerable<Booking>> GetExpiredReservationsAsync(CancellationToken ct = default);
    Task<IEnumerable<Booking>> GetByFacilityAsync(Guid facilityId, CancellationToken ct = default);
    Task<IEnumerable<Booking>> GetConfirmedArrivalsAsync(Guid facilityId, DateTime from, DateTime to, CancellationToken ct = default);
}

// BMAD.Infrastructure/Persistence/Repositories/BookingRepository.cs
public class BookingRepository : Repository<Booking>, IBookingRepository
{
    private readonly ParkingDbContext _context;
    
    public BookingRepository(ParkingDbContext context) : base(context)
    {
        _context = context;
    }
    
    public async Task<Booking> GetActiveByUserAndVehicleAsync(Guid userId, Guid vehicleId, CancellationToken ct = default)
    {
        return await _context.Bookings
            .FirstOrDefaultAsync(b => 
                b.DriverId == userId && 
                b.VehicleId == vehicleId && 
                (b.Status == BookingStatus.Reserved || b.Status == BookingStatus.Arrived),
                ct);
    }
    
    public async Task<IEnumerable<Booking>> GetExpiredReservationsAsync(CancellationToken ct = default)
    {
        return await _context.Bookings
            .Where(b => b.Status == BookingStatus.Reserved && b.ExpiresAt < DateTime.UtcNow)
            .ToListAsync(ct);
    }
    
    // ... other methods
}
```

### Unit of Work Pattern

```csharp
// BMAD.Infrastructure/Persistence/UnitOfWork/IUnitOfWork.cs
public interface IUnitOfWork : IDisposable
{
    IBookingRepository Bookings { get; }
    IFacilityRepository Facilities { get; }
    IUserRepository Users { get; }
    IVehicleRepository Vehicles { get; }
    ITransactionRepository Transactions { get; }
    
    Task<int> SaveChangesAsync(CancellationToken ct = default);
    Task BeginTransactionAsync(CancellationToken ct = default);
    Task CommitTransactionAsync(CancellationToken ct = default);
    Task RollbackTransactionAsync(CancellationToken ct = default);
}

// BMAD.Infrastructure/Persistence/UnitOfWork/UnitOfWork.cs
public class UnitOfWork : IUnitOfWork
{
    private readonly ParkingDbContext _context;
    private IBookingRepository _bookingRepository;
    private IFacilityRepository _facilityRepository;
    private IUserRepository _userRepository;
    
    public UnitOfWork(ParkingDbContext context)
    {
        _context = context;
    }
    
    public IBookingRepository Bookings => _bookingRepository ??= new BookingRepository(_context);
    public IFacilityRepository Facilities => _facilityRepository ??= new FacilityRepository(_context);
    public IUserRepository Users => _userRepository ??= new UserRepository(_context);
    
    public async Task<int> SaveChangesAsync(CancellationToken ct = default)
        => await _context.SaveChangesAsync(ct);
    
    public async Task BeginTransactionAsync(CancellationToken ct = default)
        => await _context.Database.BeginTransactionAsync(ct);
    
    public async Task CommitTransactionAsync(CancellationToken ct = default)
        => await _context.Database.CommitTransactionAsync(ct);
    
    public async Task RollbackTransactionAsync(CancellationToken ct = default)
        => await _context.Database.RollbackTransactionAsync(ct);
    
    public void Dispose()
    {
        _context?.Dispose();
    }
}
```

---

## 4. MediatR CQRS Pattern

### Commands (Write Operations)

```csharp
// BMAD.Application/Features/Booking/Commands/CreateBookingCommand.cs
public record CreateBookingCommand(Guid DriverId, Guid VehicleId, Guid FacilityId) 
    : IRequest<Result<BookingDto>>;

// BMAD.Application/Features/Booking/Commands/CreateBookingCommandHandler.cs
public class CreateBookingCommandHandler : IRequestHandler<CreateBookingCommand, Result<BookingDto>>
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly ISignalRService _signalRService;
    private readonly ILogger<CreateBookingCommandHandler> _logger;
    
    public CreateBookingCommandHandler(
        IUnitOfWork unitOfWork, 
        ISignalRService signalRService,
        ILogger<CreateBookingCommandHandler> logger)
    {
        _unitOfWork = unitOfWork;
        _signalRService = signalRService;
        _logger = logger;
    }
    
    public async Task<Result<BookingDto>> Handle(CreateBookingCommand request, CancellationToken ct)
    {
        using var transaction = await _unitOfWork.BeginTransactionAsync(ct);
        
        try
        {
            // Check if driver already has active booking
            var existingBooking = await _unitOfWork.Bookings
                .GetActiveByUserAndVehicleAsync(request.DriverId, request.VehicleId, ct);
            
            if (existingBooking != null)
                return Result<BookingDto>.Failure("You already have an active booking");
            
            // Get facility and check availability
            var facility = await _unitOfWork.Facilities.GetByIdAsync(request.FacilityId, ct);
            if (facility == null)
                return Result<BookingDto>.Failure("Facility not found");
            
            if (!facility.HasAvailableSpots())
                return Result<BookingDto>.Failure("No available spots at this facility");
            
            // Create booking
            var booking = Booking.CreateReservation(
                request.DriverId, 
                request.VehicleId, 
                request.FacilityId, 
                TimeSpan.FromMinutes(30));
            
            await _unitOfWork.Bookings.AddAsync(booking, ct);
            await _unitOfWork.SaveChangesAsync(ct);
            await _unitOfWork.CommitTransactionAsync(ct);
            
            _logger.LogInformation("Booking created: {BookingId} for driver {DriverId}", booking.Id, request.DriverId);
            
            // Broadcast spot availability update
            await _signalRService.BroadcastSpotAvailabilityAsync(request.FacilityId);
            
            return Result<BookingDto>.Success(booking.ToDto());
        }
        catch (Exception ex)
        {
            await _unitOfWork.RollbackTransactionAsync(ct);
            _logger.LogError(ex, "Failed to create booking for driver {DriverId}", request.DriverId);
            return Result<BookingDto>.Failure($"Failed to create booking: {ex.Message}");
        }
    }
}
```

### Queries (Read Operations)

```csharp
// BMAD.Application/Features/Booking/Queries/GetActiveBookingQuery.cs
public record GetActiveBookingQuery(Guid DriverId, Guid VehicleId) 
    : IRequest<Result<BookingDto>>;

// BMAD.Application/Features/Booking/Queries/GetActiveBookingQueryHandler.cs
public class GetActiveBookingQueryHandler : IRequestHandler<GetActiveBookingQuery, Result<BookingDto>>
{
    private readonly IUnitOfWork _unitOfWork;
    
    public GetActiveBookingQueryHandler(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }
    
    public async Task<Result<BookingDto>> Handle(GetActiveBookingQuery request, CancellationToken ct)
    {
        var booking = await _unitOfWork.Bookings
            .GetActiveByUserAndVehicleAsync(request.DriverId, request.VehicleId, ct);
        
        if (booking == null)
            return Result<BookingDto>.Failure("No active booking found");
        
        return Result<BookingDto>.Success(booking.ToDto());
    }
}
```

### MediatR Configuration

```csharp
// BMAD.API/Program.cs
builder.Services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(Program).Assembly));

// Register pipeline behaviors
builder.Services.AddTransient(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
builder.Services.AddTransient(typeof(IPipelineBehavior<,>), typeof(LoggingBehavior<,>));

// In Controller:
[HttpPost("bookings")]
public async Task<IActionResult> CreateBooking([FromBody] CreateBookingCommand command)
{
    var result = await _mediator.Send(command);
    return result.IsSuccess ? Ok(result) : BadRequest(result);
}
```

---

## 5. Validation (as is)

**FluentValidation + Domain Validation** (no changes from recommendation)

---

## 6. Real-Time Communication (as is)

**SignalR with Groups** (no changes from recommendation)

---

## 7. API Response Envelope (as is)

**Standardized Envelope** (no changes from recommendation)

---

## 8. Logging & Monitoring (as is)

**Serilog with structured logs** (no changes from recommendation)

---

## 9. Authorization (as is)

**Policy-based access control** (no changes from recommendation)

---

## Getting Started Checklist

- [ ] Create solution structure (5 projects: API, Domain, Application, Infrastructure, Tests)
- [ ] Configure Entity Framework Core with PostgreSQL
- [ ] Set up MediatR and pipelines (validation, logging)
- [ ] Create base domain entities and value objects
- [ ] Implement repositories and unit of work
- [ ] Set up SignalR hub for real-time updates
- [ ] Configure FluentValidation
- [ ] Set up Serilog for structured logging
- [ ] Create response envelope middleware
- [ ] Write unit tests for domain logic
- [ ] Write integration tests for command handlers

---

**Next Step:** Use this architecture document to guide development of Epic 1 stories.

