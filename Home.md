---

## 🏃 Getting Started

### Prerequisites
- Docker & Docker Compose (recommended)
- OR: .NET 8 SDK + Node.js 18+ + PostgreSQL 16

### Quick Start with Docker

1. **Clone the repository**
   ```bash
   git clone https://github.com/mhahnsjoe/CloudBoard.git
   cd CloudBoard```
2. **Set up environment variables**
   ```
   $jsonContent = @'
   {
     "ConnectionStrings": {
       "Default": "Host=localhost;Port=5432;Database=cloudboard;Username=postgres;Password=postgres"
     },
     "Jwt": {
       "Secret": "your-local-development-secret-min-32-characters",
       "Issuer": "CloudBoardAPI",
       "Audience": "CloudBoardClient"
     }
   }
   '@

   New-Item -Path "api/CloudBoard.Api/appsettings.Development.json" -ItemType "File" -Value $jsonContent -Force
   ```

Replace the JWT secret with your own value, can get one here: https://randomkeygen.com/jwt-secret

3. **Start the application**
   ```
   docker-compose up --build
   ```
4. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:5000
   - Swagger UI: http://localhost:5000/swagger

5. **Create an account**
   - Navigate to http://localhost:5173/register
   - Register with email/password
   - Start creating projects!

## 📁 Project Structure
```
CloudBoard/
├── api/                          # Backend (.NET)
│   └── CloudBoard.Api/
│       ├── Controllers/          # REST API endpoints
│       ├── Models/               # Domain entities & DTOs
│       ├── Services/             # Business logic
│       ├── Data/                 # EF Core DbContext
│       └── Program.cs            # Application startup
├── frontend/                     # Frontend (Vue 3)
│   └── src/
│       ├── components/           # Vue components
│       ├── stores/               # Pinia state management
│       ├── services/             # API client
│       ├── types/                # TypeScript interfaces
│       └── router/               # Vue Router config
├── docker-compose.yml            # Local development setup
└── README.md                     # This file
```
## 🔒 Security
- JWT tokens with 7-day expiration
- Passwords hashed with ASP.NET Core Identity (PBKDF2)
- Environment-based configuration (no secrets in code)
- CORS configured for specific origins
Protected API endpoints with [Authorize] attribute
User-isolated data (users only see their own projects)

***
