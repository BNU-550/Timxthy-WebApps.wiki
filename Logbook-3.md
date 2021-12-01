# ASP.Net Web Applications
## Task 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

Scaffolding is a code generation framework for ASP.NET Web applications. You implement scaffolding into your project when you want to quickly add code that co-operates with data models. Exploiting scaffolding can decrease the amount of time to develop stock data operations in your project.

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-5.0#overposting)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT YOUR SCREENSHOT HERE]

## Task 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Overposting happens during the model binding stage of a Razor Pages request. It occurs when a user sends data in a request that you weren't expecting to recieve, and that data is used to modify state on the server.

A solution to prevent over-posting is by using a Bind Attribute. For example, A student entity could include a Secret property that would not allow the web page to set.

## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT SCREENSHOTS HERE]