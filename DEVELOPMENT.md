# PathFinder API - Development Guide

## Quick Start

### 1. Prerequisites
- .NET 10 SDK
- SQL Server 2019 or later (or SQL Server Express)
- Visual Studio 2022 or VS Code

### 2. Clone and Setup
```bash
git clone <repository>
cd App
dotnet restore
```

### 3. Database Setup
Update `appsettings.Development.json` with your SQL Server connection string:
```json
"ConnectionStrings": {
  "DefaultConnection": "Server=YOUR_SERVER_NAME;Database=PathFinderDb_Dev;Trusted_Connection=true;Encrypt=false;"
}
```

### 4. Create Database
```bash
dotnet ef database update
```

### 5. Run Application
```bash
dotnet run
```

The API will be available at `https://localhost:5001`

## API Testing

### Using Swagger UI
Navigate to `https://localhost:5001/swagger` to test endpoints interactively.

### Using Postman/Insomnia
1. **Register User**
   ```
   POST /api/auth/register
   {
     "email": "user@example.com",
     "password": "SecurePassword123!",
     "firstName": "John",
     "lastName": "Doe"
   }
   ```

2. **Login**
   ```
   POST /api/auth/login
   {
     "email": "user@example.com",
     "password": "SecurePassword123!"
   }
   ```

3. **Use Bearer Token**
   Add header: `Authorization: Bearer <token>`

## Project Structure Explanation

### Models (Models/Entities.cs)
- **ApplicationUser**: Extended Identity user
- **UserProfile**: Detailed user information
- **Career**: Career information
- **CareerPath**: User's selected career path
- **Skill**: Available skills
- **SkillProgress**: User's progress on skills
- **StudyMaterial**: Learning content
- **CommunityPost**: Community discussions
- **Mentor**: Professional mentors
- **Payment/Subscription**: Premium features

### Services (Services/CoreServices.cs)
- **ICareerService**: Career discovery and recommendations
- **IUserProfileService**: User profile management
- **IStudyService**: Study materials and sessions
- **ISkillService**: Skill tracking and progress
- **IAICoachService**: AI-powered guidance
- **ICommunityService**: Community features
- **IAuthenticationService**: JWT authentication
- **IJobMarketService**: Job listings and insights
- **IMentorService**: Mentorship connections
- **IPaymentService**: Payments and subscriptions

### Controllers (Controllers/ApiControllers.cs)
RESTful API endpoints organized by resource:
- `/api/auth/*` - Authentication
- `/api/career/*` - Career management
- `/api/skill/*` - Skill tracking
- `/api/study/*` - Study sessions
- `/api/community/*` - Community features
- `/api/mentor/*` - Mentorship
- `/api/payment/*` - Payments

## Database Migrations

### Create New Migration
```bash
dotnet ef migrations add MigrationName
```

### Update Database
```bash
dotnet ef database update
```

### Revert Migration
```bash
dotnet ef database update PreviousMigration
```

### Remove Last Migration
```bash
dotnet ef migrations remove
```

## Configuration

### appsettings.json (Production)
- Connection string for SQL Server
- JWT secret key (change in production!)
- Feature flags

### appsettings.Development.json (Development)
- Development connection string
- Debug-level logging
- JWT dev key

### Environment Variables
Override any setting using environment variables:
```bash
export ConnectionStrings__DefaultConnection="your_connection_string"
export JwtSettings__SecretKey="your_secret_key"
```

## Logging

Logs are written to:
- **Console**: Real-time output in terminal
- **Files**: `logs/pathfinder-{date}.txt`

Change log levels in appsettings:
```json
"Logging": {
  "LogLevel": {
    "Default": "Debug",
    "Microsoft": "Warning"
  }
}
```

## Common Development Tasks

### Add New API Endpoint
1. Create service interface in `Services/CoreServices.cs`
2. Implement service logic
3. Register in `Program.cs`
4. Create controller in `Controllers/ApiControllers.cs`
5. Add [Authorize] if needed

### Add New Database Entity
1. Add class to `Models/Entities.cs`
2. Add DbSet to `PathFinderDbContext`
3. Configure relationships in `OnModelCreating`
4. Create migration: `dotnet ef migrations add EntityName`
5. Update database: `dotnet ef database update`

### Debug API Issues
1. Check logs in console
2. Verify JWT token validity (24-hour expiry)
3. Ensure user has required role/claims
4. Check database connectivity

## Performance Tips

- Use async/await for all database operations
- Add pagination for large result sets
- Implement caching for frequently accessed data
- Use indexes on frequently queried columns
- Batch database operations when possible

## Security Reminders

- **Never commit secrets** to repository
- Use strong JWT secret (min 32 characters)
- Validate input on all endpoints
- Use HTTPS in production
- Implement rate limiting
- Keep dependencies updated

## Troubleshooting

### Build Fails
```bash
dotnet clean
dotnet restore
dotnet build
```

### Database Connection Issues
- Verify SQL Server is running
- Check connection string
- Ensure database user has proper permissions

### Migration Errors
```bash
# Reset database
dotnet ef database drop -f
dotnet ef database update
```

### JWT Token Issues
- Verify secret key in appsettings
- Check token expiration
- Ensure Bearer scheme is used

## Resources

- [ASP.NET Core Documentation](https://docs.microsoft.com/aspnet/core)
- [Entity Framework Core](https://docs.microsoft.com/ef/core)
- [JWT Authentication](https://tools.ietf.org/html/rfc7519)
- [REST API Best Practices](https://restfulapi.net)

## Support

For questions or issues, contact the development team.
