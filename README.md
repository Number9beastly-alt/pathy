# PathFinder - AI-Powered Career Discovery Platform

## Overview

PathFinder is a comprehensive AI-driven platform designed to help users discover their ideal career path and acquire the skills needed to succeed. The platform combines career discovery, personalized learning, skill tracking, community features, and professional mentorship into one integrated application.

## Features

### Core Features
- **AI Career Discovery**: Intelligent career recommendations based on personality, interests, and skills
- **Career Roadmaps**: Step-by-step guidance from current skills to career goals
- **Study System**: Integrated learning with guides, quizzes, and flashcards
- **Skill Tracking**: Monitor progress across multiple skills
- **AI Career Coach**: 24/7 AI assistant for career guidance
- **Community Hub**: Connect with learners pursuing similar careers
- **Mentor Marketplace**: Connect with professional mentors
- **Resume Builder**: AI-powered resume creation and optimization
- **Job Market Insights**: Real-time job data and market trends
- **Career Simulations**: Experience careers through interactive simulations

### Additional Features
- **Achievement System**: Gamification with badges and rewards
- **Premium Subscriptions**: Tiered access to advanced features
- **Payment Integration**: Stripe integration for payments
- **User Authentication**: JWT-based authentication
- **API Documentation**: Swagger/OpenAPI documentation

## Technology Stack

- **Framework**: ASP.NET Core 10
- **Database**: SQL Server with Entity Framework Core
- **Authentication**: JWT Bearer
- **API**: RESTful API with Swagger/OpenAPI
- **Logging**: Serilog
- **ORM**: Entity Framework Core
- **Payment**: Stripe Integration

## Project Structure

```
App/
├── Models/
│   └── Entities.cs          # All domain models
├── Data/
│   └── PathFinderDbContext.cs # Database context
├── Services/
│   └── CoreServices.cs       # Business logic services
├── Controllers/
│   └── ApiControllers.cs     # API endpoints
├── Middleware/
│   └── GlobalExceptionMiddleware.cs
├── Program.cs               # Application entry point
├── appsettings.json         # Configuration
└── appsettings.Development.json
```

## Getting Started

### Prerequisites
- .NET 10 SDK
- SQL Server or SQL Server Express
- Visual Studio or VS Code

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd App
   ```

2. **Restore dependencies**
   ```bash
   dotnet restore
   ```

3. **Update database connection**
   - Edit `appsettings.json` and update the `DefaultConnection` string to point to your SQL Server instance

4. **Create database**
   ```bash
   dotnet ef database update
   ```

5. **Run the application**
   ```bash
   dotnet run
   ```

   The application will start on `https://localhost:5001` (or as configured)

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Refresh JWT token

### Careers
- `GET /api/career` - Get all careers
- `GET /api/career/{id}` - Get career details
- `GET /api/career/search/{query}` - Search careers
- `GET /api/career/recommendations` - Get personalized career recommendations

### User Profile
- `GET /api/userprofile` - Get user profile
- `PUT /api/userprofile` - Update user profile
- `GET /api/userprofile/completion` - Get profile completion percentage

### Skills
- `GET /api/skill` - Get all skills
- `GET /api/skill/{id}` - Get skill details
- `GET /api/skill/user/all` - Get user's skills
- `PUT /api/skill/{skillId}/progress` - Update skill progress

### Study
- `GET /api/study/materials/{skillId}` - Get study materials
- `POST /api/study/session` - Create study session
- `GET /api/study/history` - Get study history
- `GET /api/study/streak` - Get study streak

### AI Coach
- `POST /api/aicoach/ask` - Ask career question
- `GET /api/aicoach/suggestions` - Get career suggestions
- `GET /api/aicoach/insight/{careerId}` - Get career insights

### Community
- `GET /api/community/feed` - Get community feed
- `GET /api/community/career/{careerTag}` - Get posts by career
- `POST /api/community/post` - Create post
- `POST /api/community/{postId}/comment` - Add comment

### Job Market
- `GET /api/jobmarket/career/{careerId}` - Get jobs by career
- `GET /api/jobmarket/location/{location}` - Get jobs by location
- `GET /api/jobmarket/trending` - Get trending jobs

### Mentors
- `GET /api/mentor/expertise/{expertise}` - Get mentors by expertise
- `POST /api/mentor/request/{mentorId}` - Request mentorship
- `POST /api/mentor/session/schedule` - Schedule mentor session

### Payments
- `POST /api/payment/process` - Process payment
- `POST /api/payment/subscribe/{tier}` - Subscribe to plan
- `GET /api/payment/subscription` - Get active subscription

## Database Models

The application includes the following core entities:
- **ApplicationUser**: Extended Identity user with profile data
- **UserProfile**: Detailed user information and preferences
- **Career**: Career information and requirements
- **CareerPath**: User's selected career path
- **Roadmap**: Step-by-step career progression plan
- **Skill**: Available skills to learn
- **SkillProgress**: User's progress on each skill
- **StudyMaterial**: Learning content
- **StudySession**: User's study activities
- **Achievement**: User badges and milestones
- **CommunityPost/Comment**: Community discussions
- **Mentor/MentorRelationship**: Mentorship connections
- **Subscription/Payment**: Premium features and payments
- **JobOpportunity**: Available job listings

## Configuration

### JWT Settings
Update the JWT settings in `appsettings.json`:
```json
"JwtSettings": {
  "SecretKey": "your-secret-key-at-least-32-chars",
  "Issuer": "PathFinder",
  "Audience": "PathFinderUsers",
  "ExpiryMinutes": 1440
}
```

### Database Connection
Update the connection string for your environment:
```json
"ConnectionStrings": {
  "DefaultConnection": "Server=YOUR_SERVER;Database=PathFinderDb;Trusted_Connection=true;"
}
```

## Development

### Running Migrations
```bash
# Create migration
dotnet ef migrations add MigrationName

# Update database
dotnet ef database update

# Revert last migration
dotnet ef database update PreviousMigrationName
```

### Logging
Logs are written to:
- Console output
- `logs/pathfinder-{date}.txt` files

## Future Enhancements

- Mobile app (iOS/Android)
- Advanced AI recommendations using machine learning
- VR job experience simulations
- Scholarship discovery integration
- Global job matching
- Video interview preparation
- Networking features

## Contributing

[Add contribution guidelines]

## License

[Add license information]

## Support

For support, email support@pathfinder.com or open an issue on the repository.

## Roadmap

- Phase 1: Core platform launch (✓ In Progress)
- Phase 2: Mobile apps and AI enhancements
- Phase 3: International expansion
- Phase 4: Enterprise partnerships
- Phase 5: VR experiences and advanced analytics
