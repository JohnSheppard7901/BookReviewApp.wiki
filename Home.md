This project is a fullstack web application built with ASP.NET Core MVC.  
The purpose is to deepen the understanding of .NET backend development while building a functional Book Review application with both JSON endpoints and server-side rendered Razor Views.

The application allows users to manage books, genres, and reviews, combining backend logic (C#, EF Core, PostgreSQL) with frontend rendering (Razor Views, HTML forms).

---

## Implementation Workflow

### Backend:

0. [Setup & Project Creation](0.-Setup-&-Project-Creation)  
   Create the ASP.NET Core MVC project, configure dependencies, and prepare the basic folder structure.

1. [Persistence Layer](1.-Persistence-Layer)  
   Configure EF Core, set up the `AppDbContext`, define `DbSet`s, and connect to PostgreSQL using Docker.

3. [Entities Models](2.-Entities-Models)  
   Define the core domain models (`User`, `Book`, `Genre`, `Review`) and configure relationships using EF Core.

4. [DTOs and Mapping](3.-Dtos-and-Mapping)  
   Design Create/Update/Response DTOs and implement mapping logic to separate domain models from API responses.

5. [Service Layer](4.-Service-Layer)  
   Implement business logic and coordinate data access between controllers and the persistence layer.

6. [MVC vs API Controllers in ASP.NET Core](5.-MVC-vs-API-Controllers-in-ASP.NET-Core)  
   Explain the conceptual and practical differences between MVC Controllers (Views) and API Controllers (JSON).

7. [API Controller](6.-API-Controller)  
   Implement REST-style endpoints that return JSON responses for CRUD operations.

8. [MVC Controller](7.-MVC-Controller)  
   Implement controllers that return Razor Views and handle user interactions via forms.


### Frontend - MVC Views & Razor Syntax:

1. [Razor Views Basics](Razor-Views-Basics)  
    Introduction to Razor syntax, model binding in views, layout pages, and rendering dynamic server-side content using `.cshtml` files.

2. [HTML Forms in Razor Views](HTML-Forms-in-Razor-Views)  
   Build forms for creating and editing entities using Razor syntax and model binding.

10. [Selenium (UI Test Automation Tool)](Selenium-(UI-Test-Automation-Tool))  
    Introduce UI test automation with Selenium to validate end-to-end user interactions.
