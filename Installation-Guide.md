# Installation Guide

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** v20 LTS or higher - [Download](https://nodejs.org/)
- **.NET SDK 10** - [Download](https://dotnet.microsoft.com/download)
- **PostgreSQL** 14+ - [Download](https://www.postgresql.org/download/)
- **Git** - [Download](https://git-scm.com/)

## Installation Steps

### 1. Clone Repository
```bash
git clone https://github.com/Wickedviruz/MealCraft.git
cd MealCraft
```

### 2. Install Dependencies
```bash
# Install all project dependencies
npm install
npm run install:all
```

This will install:
- Root dependencies
- Frontend dependencies (Vue, Vite, etc.)
- Backend dependencies (via NuGet restore)

### 3. Configure Database

**Create PostgreSQL database:**
```sql
CREATE DATABASE mealcraft;
CREATE USER mealcraft_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE mealcraft TO mealcraft_user;
```

**Update connection string** in `backend/MealPlanner.Api/appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=mealcraft;Username=mealcraft_user;Password=your_password"
  }
}
```

### 4. Run Database Migrations
```bash
cd backend/MealPlanner.Api
dotnet ef database update
cd ../..
```

### 5. Start Application

**Option A: Run everything**
```bash
npm run dev
```

**Option B: Run separately**
```bash
# Terminal 1 - Backend
npm run dev:backend

# Terminal 2 - Frontend
npm run dev:frontend
```

### 6. Access Application

- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:5000
- **API Docs:** http://localhost:5000/swagger

## Troubleshooting

### Port Already in Use

**Frontend (5173):**
```bash
# Change port in frontend/vite.config.js
server: {
  port: 3000
}
```

**Backend (5000):**
```bash
# Change in backend/MealPlanner.Api/Properties/launchSettings.json
```

### Database Connection Failed

- Verify PostgreSQL is running
- Check connection string
- Ensure database exists
- Verify user permissions

### Dependencies Not Installing
```bash
# Clear caches
npm cache clean --force
dotnet nuget locals all --clear

# Reinstall
rm -rf node_modules package-lock.json
npm install
```

## Next Steps

- Read [Development Workflow](Development-Workflow)
- Check [Project Structure](Project-Structure)
- Browse [open issues](https://github.com/Wickedviruz/MealCraft/issues)