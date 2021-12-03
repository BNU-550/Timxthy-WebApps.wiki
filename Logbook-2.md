# ASP.Net Web Applications

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 5.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-5.0)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/Q4VLQ4bn)

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

[Code](https://github.com/BNU-550/Timxthy-WebApps/tree/main/RazorMovies)

![3 Movies](https://github.com/BNU-550/Timxthy-WebApps/blob/main/RazorMovies/RPM-Images/Screenshot%202021-12-03%20023359.png)

![Models](https://github.com/BNU-550/Timxthy-WebApps/blob/main/RazorMovies/RPM-Images/Screenshot%202021-12-03%20023533.png)

 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 5.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-5.0&tabs=visual-studio)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/XsXjq5mZ)

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

[Code](https://github.com/BNU-550/Timxthy-WebApps/tree/main/MvcMovie)

![main](https://github.com/BNU-550/Timxthy-WebApps/blob/main/MvcMovie/MVC-IMAGE/Screenshot%202021-12-03%20055831.png)

![proof](https://github.com/BNU-550/Timxthy-WebApps/blob/main/MvcMovie/MVC-IMAGE/Screenshot%202021-12-03%20060050.png)

## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

ASP.NET Core 5.0 Razor Pages Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[Code](https://github.com/BNU-550/Timxthy-WebApps/tree/main/RazorContoso)

![Homne](https://github.com/BNU-550/Timxthy-WebApps/blob/main/RazorContoso/CONIMAGE/Screenshot%202021-12-03%20130342.png)

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

ASP.NET Core 5.0 MVC Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[INSERT A LINK TO YOUR GITHUB CODE HERE]
[INSERT SCREENSHOTS HERE WHICH INCLUDE YOUR NAME]

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

Entity Framework enables us to use LINQ queries (C#/VB.NET) to extract data from the underlying database. The database will translate this LINQ queries to the database-specific query language (e.g. SQL for a relational database). EF also enables us to perform raw SQL queries directly to the database.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 

Database First: This allows you to reverse engineer a model from an existing database.

Model First: This defines your model in an Entity Framework designer which then generates SQL. This will build a database schema to monitor your model and then perform SQL which creates a schema in your database.

Code First: You start with the domain of your app and start building classes for your Domain Entity.


Each of these concepts differ from one another.  Database first reverses a model from an existing database. Which is its only command. Model First uses SQL which does not use code to test the different uses of databases and Code First is using only code to successfully build a working domain.

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

Scaffolding and adding a model.
