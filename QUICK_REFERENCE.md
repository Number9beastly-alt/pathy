# PathFinder Quick Reference

## 🚀 Quick Start (5 minutes)

```bash
# 1. Navigate to project
cd C:\Users\CBJ2r\source\repos\App

# 2. Update connection string in appsettings.Development.json
# Change: "Server=.;Database=PathFinderDb_Dev;..."

# 3. Create database
dotnet ef database update

# 4. Run application
dotnet run

# 5. Open browser
# Swagger: https://localhost:5001/swagger
# API: https://localhost:5001
```

## 📋 File Structure at a Glance

| File | Purpose | Lines |
|------|---------|-------|
| `Program.cs` | ASP.NET Core setup | 120 |
| `Models/Entities.cs` | Database entities | 500+ |
| `Data/PathFinderDbContext.cs` | EF Core context | 200+ |
| `Services/CoreServices.cs` | Business logic | 600+ |
| `Controllers/ApiControllers.cs` | API endpoints | 800+ |

## 🔑 Key Classes

### Models
- `ApplicationUser` - Users with extended profile
- `Career` - Career information
- `Skill` - Skills to learn
- `CareerPath` - User's path selection
- `Roadmap` - Learning milestones
- `Achievement` - Badges/rewards

### Services
- `ICareerService` - Career management
- `ISkillService` - Skill tracking
- `IStudyService` - Learning
- `IAICoachService` - AI guidance
- `IAuthenticationService` - Auth/JWT
- `IPaymentService` - Subscriptions

### Controllers (all with [Authorize])
- `CareerController` - `/api/career/*`
- `SkillController` - `/api/skill/*`
- `StudyController` - `/api/study/*`
- `CommunityController` - `/api/community/*`
- `MentorController` - `/api/mentor/*`
- `PaymentController` - `/api/payment/*`

## 🔐 Authentication Flow

```
1. POST /api/auth/register      → Creates user
2. POST /api/auth/login         → Returns JWT token
3. Add header: Authorization: Bearer {token}
4. Access protected endpoints   → JWT validated
5. Token expires in 24 hours    → Use refresh endpoint
```

## 📊 Database Setup

```bash
# Initial setup
dotnet ef database update

# After model changes
dotnet ef migrations add FeatureName
dotnet ef database update

# Revert changes
dotnet ef database update PreviousMigration

# Reset database
dotnet ef database drop -f
dotnet ef database update
```

## 🧪 Testing with Postman/Curl

### Register User
```bash
curl -X POST https://localhost:5001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123!@#",
    "firstName": "John",
    "lastName": "Doe"
  }'
```

### Login
```bash
curl -X POST https://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123!@#"
  }'
```

### Get All Careers
```bash
curl https://localhost:5001/api/career
```

### Get User Profile (needs token)
```bash
curl https://localhost:5001/api/userprofile \
  -H "Authorization: Bearer eyJhbGc..."
```

## 🛠️ Common Commands

| Command | Purpose |
|---------|---------|
| `dotnet run` | Start app |
| `dotnet build` | Compile code |
| `dotnet clean` | Clean build |
| `dotnet test` | Run tests |
| `dotnet ef migrations add Name` | Create migration |
| `dotnet ef database update` | Apply migrations |
| `dotnet add package PkgName` | Add NuGet package |

## 📁 Adding New Features

### 1. Add API Endpoint

**Step 1**: Create Service Interface + Implementation in `Services/CoreServices.cs`
```csharp
public interface IMyService
{
    Task<Data> GetDataAsync(string id);
}

public class MyService : IMyService
{
    public async Task<Data> GetDataAsync(string id)
    {
        // Implementation
    }
}
```

**Step 2**: Register in `Program.cs`
```csharp
builder.Services.AddScoped<IMyService, MyService>();
```

**Step 3**: Create Controller in `Controllers/ApiControllers.cs`
```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize]
public class MyController : ControllerBase
{
    private readonly IMyService _service;

    [HttpGet("{id}")]
    public async Task<ActionResult> GetData(string id)
    {
        var data = await _service.GetDataAsync(id);
        return Ok(data);
    }
}
```

### 2. Add Database Entity

**Step 1**: Add class to `Models/Entities.cs`
```csharp
public class MyEntity
{
    public string Id { get; set; } = Guid.NewGuid().ToString();
    public string Name { get; set; } = string.Empty;
    // properties...
}
```

**Step 2**: Add DbSet to `PathFinderDbContext.cs`
```csharp
public DbSet<MyEntity> MyEntities { get; set; }
```

**Step 3**: Configure relationships (optional)
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Your configuration
}
```

**Step 4**: Create migration
```bash
dotnet ef migrations add AddMyEntity
dotnet ef database update
```

## 🔍 Debugging Tips

### Check Logs
- Console output shows real-time logs
- File logs in `logs/pathfinder-{date}.txt`

### Common Issues

**Build Fails**
```bash
dotnet clean
dotnet restore
dotnet build
```

**Database Error**
```bash
# Verify connection string
# Check SQL Server is running
# Verify database permissions
```

**JWT Token Invalid**
```bash
# Check token hasn't expired (24 hours)
# Verify secret key matches between auth and validation
# Check Bearer scheme usage
```

## 🚀 Deployment Checklist

- [ ] Update connection string (production DB)
- [ ] Set strong JWT secret key
- [ ] Configure CORS origins
- [ ] Set `ASPNETCORE_ENVIRONMENT=Production`
- [ ] Configure SSL certificates
- [ ] Set up logging
- [ ] Test all endpoints
- [ ] Database backup strategy
- [ ] Rate limiting configured
- [ ] Error monitoring setup

## 📚 Documentation Files

- `README.md` - Project overview
- `DEVELOPMENT.md` - Development guide
- `BUILD_SUMMARY.md` - Build details
- `QUICK_REFERENCE.md` - This file

## 🆘 Getting Help

1. **Compilation errors**: Check that all using statements are present
2. **Runtime errors**: Check logs in console or `logs/` folder
3. **Database issues**: Verify connection string and SQL Server running
4. **API not responding**: Check if app is running on correct port
5. **Authentication issues**: Verify JWT secret key configuration

## 💡 Pro Tips

- Use Swagger UI for interactive API testing
- Enable debug logging for troubleshooting
- Use Postman/Insomnia for API testing
- Check database directly for verification
- Use `async/await` for all DB operations
- Keep migrations small and focused
- Document your API endpoints
- Test error scenarios

## 🎯 Development Workflow

```
1. Create feature branch
2. Make code changes
3. Run dotnet build to verify
4. Create/update migrations if needed
5. Test endpoints in Swagger
6. Commit changes
7. Create pull request
8. Deploy to staging
9. Test in staging
10. Deploy to production
```

---

For detailed information, see `DEVELOPMENT.md`
