# Warehouse Inventory Management System

Warehouse Inventory Management System is an open-source inventory and warehouse operations platform built with ASP.NET Core 9. It combines a web UI, REST-style backend endpoints, and a clean monolithic architecture designed for maintainability, extensibility, and straightforward deployment.

The application covers core inventory workflows such as purchasing, sales, stock movement, returns, adjustments, stock counts, reporting, and user administration.

## Overview

- ASP.NET Core 9.0 application targeting `net9.0`
- Monolithic Clean Architecture with separated `Core`, `Infrastructure`, and `Presentation` layers
- CQRS-style application flow with MediatR
- Entity Framework Core 9 with SQL Server support
- ASP.NET Core Identity and JWT-based authentication
- Razor Pages frontend enhanced with Vue.js
- Syncfusion UI components, AdminLTE, and Axios-based client communication
- Built-in seed data for system setup and demo scenarios

## Solution Structure

```text
Core/
  Application/
  Domain/

Infrastructure/
  Infrastructure/

Presentation/
  ASPNET/
```

- `Core/Application`: use cases, commands, queries, validation, and application contracts
- `Core/Domain`: domain entities and business models
- `Infrastructure/Infrastructure`: EF Core persistence, repositories, identity, email, logging, and seeders
- `Presentation/ASPNET`: ASP.NET Core host, backend controllers, Razor Pages frontend, static assets, and configuration

## Functional Coverage

The system includes modules for:

- Customer management
- Vendor management
- Product and product group management
- Unit of measure and warehouse management
- Sales orders and sales returns
- Purchase orders and purchase returns
- Delivery orders and goods receipts
- Transfer in and transfer out
- Positive and negative stock adjustments
- Scrapping and stock counts
- Transaction, stock, movement, sales, and purchase reporting
- Company settings, taxes, number sequences, and user administration

## Technology Stack

### Backend

- ASP.NET Core 9
- Entity Framework Core 9
- SQL Server
- MediatR
- AutoMapper
- FluentValidation
- Serilog
- ASP.NET Core Identity
- JWT authentication
- MailKit / MimeKit
- Swagger via Swashbuckle

### Frontend

- ASP.NET Core Razor Pages
- Vue.js
- Syncfusion Community Edition
- AdminLTE
- Axios
- Bootstrap

## Getting Started

### Prerequisites

- .NET 9 SDK
- SQL Server or SQL Server Express
- Visual Studio 2022 or later, or the .NET CLI

### Configuration

Update the following settings in [Presentation/ASPNET/appsettings.json](/c:/Work/Alex_github/Asp.Net-Core-Inventory-Order-Management-System/Presentation/ASPNET/appsettings.json):

- `ConnectionStrings:DefaultConnection`
- `Jwt`
- `SmtpSettings`
- `AspNetIdentity:DefaultAdmin`
- `IsDemoVersion`

The default configuration uses:

- Database provider: `SqlServer`
- Default local URL: `http://localhost:5000`

### Run with Visual Studio

1. Open `Indotalent.sln` in Visual Studio.
2. Set `Presentation/ASPNET` as the startup project if needed.
3. Update the database connection string in `appsettings.json`.
4. Build and run the solution.

### Run with .NET CLI

```powershell
dotnet restore
dotnet build Indotalent.sln
dotnet run --project Presentation/ASPNET/ASPNET.csproj
```

## Database Initialization and Seed Data

On startup, the application creates the database automatically using EF Core `EnsureCreated()` if it does not already exist.

The application also seeds:

- system data such as roles, the default administrator, company data, and system warehouse
- demo data when `IsDemoVersion` is set to `true`

Default admin credentials from the current configuration:

- Email: `admin@root.com`
- Password: `123456`

For production use, replace these values before deployment.

## API and UI

The project hosts both:

- backend controllers under the ASP.NET Core application
- a server-rendered Razor Pages frontend with Vue.js enhancements

Swagger is included as a package dependency and can be enabled based on the application configuration and startup setup.

## Deployment

Because the application is packaged as a single ASP.NET Core web host, deployment is straightforward for environments such as IIS.

Typical deployment flow:

1. Publish the `Presentation/ASPNET` project.
2. Copy the published output to the target server.
3. Configure IIS or another host to run the application.
4. Provide the correct database, JWT, and SMTP settings for the target environment.

Microsoft IIS deployment guidance:

- https://learn.microsoft.com/aspnet/core/tutorials/publish-to-iis

## Demo

- URL: https://whms-lte-fs.csharpasp.net/
- Username: `admin@root.com`
- Password: `123456`

## Third-Party Components

This project uses community and open-source components including:

- Syncfusion Community Edition
- AdminLTE
- Vue.js
- Bootstrap
- Axios

Please review the respective licenses and usage terms for those dependencies before commercial use.

## License

This project is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

- License text: [LICENSE.txt](/c:/Work/Alex_github/Asp.Net-Core-Inventory-Order-Management-System/LICENSE.txt)
- Official license page: http://creativecommons.org/licenses/by/4.0/

Attribution must be preserved in accordance with the license terms.
