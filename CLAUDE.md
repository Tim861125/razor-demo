# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an ASP.NET Core 8.0 Razor Pages web application with the following characteristics:
- Uses C# with nullable reference types enabled
- Follows standard ASP.NET Core MVC pattern with Razor Pages
- Uses Bootstrap 5 for UI styling
- Includes jQuery for client-side scripting
- Has HTTPS redirection and HSTS enabled for production

## Development Commands

### Build and Run
```bash
# Build the application
dotnet build

# Run the application (development)
dotnet run

# Run with specific profile
dotnet run --launch-profile https

# Watch for changes and auto-reload (if available)
dotnet watch run
```

### Testing
```bash
# Run tests (if test projects exist)
dotnet test
```

### Publishing
```bash
# Publish for deployment
dotnet publish -c Release -o publish/
```

## Architecture

### Project Structure
- **Program.cs**: Application entry point and service configuration
- **Pages/**: Razor Pages with associated PageModel classes
  - Each page has `.cshtml` (view) and `.cshtml.cs` (PageModel) files
  - **Shared/**: Shared layouts and partial views
  - **_Layout.cshtml**: Main layout template
- **wwwroot/**: Static files (CSS, JS, images)
  - Uses Bootstrap 5 and jQuery
  - **css/site.css**: Custom application styles
  - **js/site.js**: Custom JavaScript

### Key Configuration
- **launchSettings.json**: Development server configuration (ports: HTTP 5040, HTTPS 7273)
- **appsettings.json**: Application configuration
- **appsettings.Development.json**: Development-specific settings

### Page Model Pattern
- Pages inherit from `PageModel` base class
- Handler methods follow naming convention: `OnGet()`, `OnPost()`, etc.
- Dependency injection configured in constructor
- ViewData used for passing data to views

### Namespace Convention
- Root namespace: `razor_demo`
- Page models in `razor_demo.Pages` namespace

## Development Notes

- The application uses implicit usings (enabled in .csproj)
- Bootstrap and jQuery are included via libman/CDN in wwwroot/lib/
- Static files served from wwwroot with version appending for cache busting
- Error handling configured with custom Error page for production
- HSTS (HTTP Strict Transport Security) enabled for production builds