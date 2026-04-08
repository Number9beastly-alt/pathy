# PathFinder Enterprise Quick Start Guide

## 🚀 Quick Setup

### Prerequisites
- .NET 10 SDK
- SQL Server (LocalDB or full)
- Visual Studio 2022/2026

### 1. Database Setup
```powershell
# Apply migrations
dotnet ef database update

# Or use Package Manager Console in Visual Studio
Update-Database
```

### 2. Run Application
```powershell
dotnet run
```

Access at: `https://localhost:7000` or `http://localhost:5000`

### 3. Swagger Documentation
`https://localhost:7000/swagger/index.html`

### 4. Hangfire Dashboard
`https://localhost:7000/hangfire`

---

## 📖 Common Patterns

### Pattern 1: Creating New CQRS Handlers

**File**: `Handlers/YourFeatureHandlers.cs`

```csharp
using MediatR;

namespace PathFinder.Handlers;

// Query
public record GetUsersQuery : IRequest<List<UserProfileDto>>;

// Command
public record CreateUserCommand(CreateUserDto User) : IRequest<UserProfileDto>;

// Query Handler
public class GetUsersQueryHandler : IRequestHandler<GetUsersQuery, List<UserProfileDto>>
{
    private readonly PathFinderDbContext _context;
    private readonly IMapper _mapper;

    public GetUsersQueryHandler(PathFinderDbContext context, IMapper mapper)
    {
        _context = context;
        _mapper = mapper;
    }

    public async Task<List<UserProfileDto>> Handle(GetUsersQuery request, CancellationToken cancellationToken)
    {
        var users = await _context.Users.ToListAsync(cancellationToken);
        return _mapper.Map<List<UserProfileDto>>(users);
    }
}

// Command Handler
public class CreateUserCommandHandler : IRequestHandler<CreateUserCommand, UserProfileDto>
{
    private readonly PathFinderDbContext _context;
    private readonly IMapper _mapper;

    public CreateUserCommandHandler(PathFinderDbContext context, IMapper mapper)
    {
        _context = context;
        _mapper = mapper;
    }

    public async Task<UserProfileDto> Handle(CreateUserCommand request, CancellationToken cancellationToken)
    {
        var user = _mapper.Map<ApplicationUser>(request.User);
        _context.Users.Add(user);
        await _context.SaveChangesAsync(cancellationToken);
        return _mapper.Map<UserProfileDto>(user);
    }
}
```

### Pattern 2: Creating Validators

**File**: `Validators/YourValidator.cs`

```csharp
using FluentValidation;

public class YourEntityValidator : AbstractValidator<YourEntity>
{
    public YourEntityValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name is required")
            .MinimumLength(3).WithMessage("Minimum 3 characters")
            .MaximumLength(100).WithMessage("Maximum 100 characters");

        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email required")
            .EmailAddress().WithMessage("Invalid email");
    }
}
```

### Pattern 3: Using SignalR for Real-Time Updates

**Server Side**:
```csharp
public async Task NotifyUserProgress(string userId, int progress)
{
    await _notificationHub.SendProgressUpdate(userId, "Career Name", progress);
}
```

**Client Side (JavaScript)**:
```javascript
const connection = new signalR.HubConnectionBuilder()
    .withUrl("/hubs/notifications")
    .withAutomaticReconnect()
    .build();

connection.on("ProgressUpdated", (data) => {
    console.log(`Progress: ${data.progress}%`);
    updateProgressBar(data.progress);
});

connection.start();
```

### Pattern 4: Queuing Background Jobs

```csharp
using Hangfire;

// One-time job
BackgroundJob.Enqueue<BackgroundJobHandler>(
    x => x.SendWelcomeEmailAsync("user@example.com", "John Doe"));

// Delayed job (run in 5 minutes)
BackgroundJob.Schedule<BackgroundJobHandler>(
    x => x.SendWelcomeEmailAsync("user@example.com", "John Doe"),
    TimeSpan.FromMinutes(5));

// Recurring job (daily at 9 AM)
RecurringJob.AddOrUpdate<BackgroundJobHandler>(
    "daily-reports",
    x => x.GenerateWeeklyDigestAsync("user-id"),
    Cron.Daily(9, 0));
```

### Pattern 5: Using Caching

```csharp
public async Task<List<CareerDto>> GetCareers()
{
    const string cacheKey = "all_careers";
    var cached = await _cache.GetAsync(cacheKey);

    if (cached != null)
    {
        return JsonSerializer.Deserialize<List<CareerDto>>(cached);
    }

    var careers = await _context.Careers.ToListAsync();
    var dto = _mapper.Map<List<CareerDto>>(careers);

    await _cache.SetAsync(cacheKey, JsonSerializer.SerializeToUtf8Bytes(dto), 
        new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(1) });

    return dto;
}
```

### Pattern 6: API Response Wrapper

**Always return wrapped responses**:
```csharp
[HttpGet("{id}")]
public async Task<IActionResult> GetCareer(string id)
{
    var career = await _mediator.Send(new GetCareerByIdQuery(id));

    if (career == null)
        return NotFound(ApiResponse<CareerDetailDto>.FailureResponse("Career not found", null, 404));

    return Ok(ApiResponse<CareerDetailDto>.SuccessResponse(career));
}

[HttpPost]
public async Task<IActionResult> CreateCareer([FromBody] CreateCareerDto dto)
{
    var result = await _mediator.Send(new CreateCareerCommand(dto));
    return CreatedAtAction(nameof(GetCareer), new { id = result.Id },
        ApiResponse<CareerDetailDto>.SuccessResponse(result, "Created successfully", 201));
}
```

---

## 🔧 Configuration Tips

### Enable Redis Caching
**appsettings.json**:
```json
{
  "ConnectionStrings": {
    "Redis": "localhost:6379"
  }
}
```

### Configure Email Service
**appsettings.json**:
```json
{
  "EmailSettings": {
    "Host": "smtp.gmail.com",
    "Port": "587",
    "Username": "your-email@gmail.com",
    "Password": "your-app-password",
    "FromEmail": "noreply@pathfinder.com"
  }
}
```

### Azure OpenAI Setup
```json
{
  "AzureOpenAI": {
    "Endpoint": "https://your-resource.openai.azure.com/",
    "ApiKey": "your-api-key",
    "DeploymentName": "gpt-4"
  }
}
```

### Feature Flags
```json
{
  "FeatureManagement": {
    "NewRecommendationEngine": false,
    "BetaFeatures": false,
    "PremiumOnly": true
  }
}
```

---

## 🧪 Testing Commands

### Run Application
```powershell
dotnet run
```

### Build Solution
```powershell
dotnet build
```

### Run Migrations
```powershell
dotnet ef database update
```

### Create Migration
```powershell
dotnet ef migrations add MigrationName
```

### View Logs
```powershell
Get-Content .\logs\pathfinder-*.txt -Tail 50
```

---

## 🔍 Debugging Tips

### Enable Sensitive Data Logging
In `Program.cs` (Development only):
```csharp
options.EnableSensitiveDataLogging(builder.Environment.IsDevelopment());
```

### Check Hangfire Jobs
Visit: `https://localhost:7000/hangfire`
- View all jobs
- Check recurring jobs
- Review job history

### Monitor SignalR Connections
Add logging to hub:
```csharp
public override async Task OnConnectedAsync()
{
    _logger.LogInformation($"User {Context.ConnectionId} connected");
    await base.OnConnectedAsync();
}
```

### Validate Mappings
```csharp
var config = new MapperConfiguration(cfg => cfg.AddProfile<EntityMappingProfiles>());
config.AssertConfigurationIsValid();
```

---

## 📊 Performance Tips

1. **Use AsNoTracking() for read-only queries**:
   ```csharp
   .AsNoTracking().ToListAsync()
   ```

2. **Enable lazy loading properly**:
   ```csharp
   var user = await _context.Users.Include(u => u.CareerPaths).FirstOrDefaultAsync();
   ```

3. **Leverage pagination**:
   ```csharp
   var page = await _context.Careers
       .Skip((pageNumber - 1) * pageSize)
       .Take(pageSize)
       .ToListAsync();
   ```

4. **Use Hangfire for long operations**:
   ```csharp
   BackgroundJob.Enqueue<LongRunningService>(x => x.ProcessDataAsync());
   ```

5. **Cache frequently accessed data**:
   - Career listings
   - Skill definitions
   - User profiles

---

## 🚨 Common Issues & Solutions

### Issue: Hangfire jobs not running
**Solution**: 
- Check SQL Server connection string
- Ensure `AddHangfireServer()` is called
- Check `/hangfire` dashboard for errors

### Issue: SignalR connection drops
**Solution**:
- Ensure CORS policy includes SignalR endpoints
- Check firewall/proxy settings
- Verify client reconnection logic

### Issue: Slow database queries
**Solution**:
- Add indexes (check DbContext)
- Use AsNoTracking() for reads
- Enable query splitting for complex joins
- Monitor SQL queries in logs

### Issue: AutoMapper errors
**Solution**:
- Validate configuration on startup
- Check DTO property names match entity properties
- Use ForMember() for complex mappings

---

## 📚 Useful Links

- [MediatR Documentation](https://github.com/jbogard/MediatR)
- [FluentValidation Docs](https://fluentvalidation.net/)
- [AutoMapper Wiki](https://automapper.org/)
- [SignalR Documentation](https://learn.microsoft.com/en-us/aspnet/core/signalr/)
- [Hangfire Dashboard](https://www.hangfire.io/)
- [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/)

---

## 💡 Next Steps

1. **Create new features** using CQRS patterns
2. **Add validators** for new DTOs
3. **Implement SignalR** features as needed
4. **Queue jobs** for async operations
5. **Configure caching** for performance
6. **Deploy** to production with Docker

---

**Happy coding! 🎉**

Your PathFinder platform is now enterprise-ready and can scale to millions of users!

