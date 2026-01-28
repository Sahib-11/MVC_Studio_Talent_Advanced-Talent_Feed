# Talent Standard Task Code Repository

This project helps interns at MVP Studio understand how ReactJS, C# Web API, and MongoDB are used in the Talent Code Architecture.

## Prerequisites

- .NET 8.0 SDK
- Docker Desktop
- Node.js and npm

## Quick Start

### 1. Start Docker Services

```bash
docker-compose up -d
```

This will start MongoDB on port 27017.

### 2. Build React Frontend

```bash
cd App/Talent.App.WebApp/wwwroot/js/react
npm install
npm run build
```

### 3. Start Microservices

Open separate terminals for each service:

```bash
# Terminal 1 - Identity Service (Port 60998)
dotnet run --project Talent.Services.Identity/Talent.Services.Identity.csproj

# Terminal 2 - Profile Service (Port 60290)
dotnet run --project Talent.Services.Profile/Talent.Services.Profile.csproj

# Terminal 3 - Listing Service (Port 51689)
dotnet run --project Talent.Services.Listing/Talent.Services.Talent.csproj

# Terminal 4 - API Gateway (Port 60880)
dotnet run --project Talent.Api/Talent.Api.csproj

# Terminal 5 - Web Application (Port 5000)
dotnet run --project App/Talent.App.WebApp/Talent.App.WebApp.csproj
```

### 4. Access the Application

Open your browser and navigate to: `http://localhost:5000`

## Standard Tasks

### Module 1: Talent Profile Page

* LinkedIn URL & GitHub URL
* Description
* User Details Component
* Address
* Nationality
* Languages
* Skills
* Work experience
* Visa status
* Job seeking status
* Photo upload

### Module 2: Talent Feed Page

* Front-end
  * Add AJAX calls to retrieve data from the controllers
* Back-end
  * Build action methods in controllers and services to fetch data from the database

## Project Structure

- **Microservices:**
  - `Talent.Services.Identity` - Authentication and user management
  - `Talent.Services.Profile` - User profile management
  - `Talent.Services.Listing` - Job listings and talent matching
  - `Talent.Api` - API Gateway
- **Web Application:**
  - `App/Talent.App.WebApp` - Frontend React application

## Database

The application uses MongoDB running in Docker:
- **Host:** localhost:27017
- **Database:** TalentDb
- **Username:** TalentAppUser
- **Password:** m4tWXQC

All services are configured to connect to the local Docker MongoDB instance.

## Development Guidelines

### React Best Practices

- Use ES6 and JSX syntax
- Manage component state with React hooks
- Add styles to `TalentTheme.css` instead of inline styles
- Use plain JavaScript (not TypeScript)
- Limit jQuery usage to AJAX calls only
- Use AJAX to communicate with controllers

### Common JSX Gotchas

- Use `className` instead of `class`
- Use `tabIndex` instead of `tabindex`
- Always close tags: `<img />`, `<input />`
- Wrap multiple elements in a parent or Fragment
- Remember to run webpack: `npm run build`
- Clear browser cache when needed

## Troubleshooting

### Port Already in Use

```bash
# Find and kill process on port (e.g., 60290)
lsof -ti:60290 | xargs kill -9
```

### MongoDB Connection Issues

```bash
# Check Docker container is running
docker ps

# Restart Docker services
docker-compose restart
```

### Service Won't Start

```bash
# Clean and rebuild
dotnet clean
dotnet build
dotnet run
```

## Stopping Services

### Stop .NET Services
Press `Ctrl+C` in each terminal window.

### Stop Docker
```bash
docker-compose down
```

## React Resources

- [React Documentation](https://reactjs.org/docs/hello-world.html)
- [React Fragments](https://reactjs.org/docs/fragments.html)

## Service Ports

| Service | Port |
|---------|------|
| Identity | 60998 |
| Profile | 60290 |
| Listing | 51689 |
| API Gateway | 60880 |
| Web App | 5000 |
| MongoDB | 27017 |
