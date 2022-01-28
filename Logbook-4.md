# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue


**1. What is it?**

Git is a software used for tracking changes in any set of files, typically used for organising work amongst programmers collaboratively developing code during software development.

**2. What is commit, push and pull**

Commit captures the current phase of your program, the Push function transfers all files and code to your repository and pull is to get request any file that you desire to change.


**3. What is clone**

A git clone is mainly used to point to an existing repository and make a copy of that repository at a new directory, at an alternative location.

**4. What is branching**

Branching represents a series of commits.

**5. What is a pull request**

This is when another coder wishes to view your code.


**6. What is an Issue**

Git issues is a tracking tool that is built into your repository

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is the procedure of minimizing code and markup in your web pages and script files. It is one of the key methods used to decrease load intervals and bandwidth usage on websites. Minification noticeably improves site speed and accessibility, directly converting into a superior user experience.

## Question 3 (4 marks) – Explain what Bootstrap is 
Bootstrap is a free and open-source front-end development framework for the construction of websites and web apps. In computers, the term bootstrap translates to boot (Which means to load a program into a computer using a significantly lesser initial program to load into a chosen program (which is usually an operating system).


## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

Both the login and sign up are built into the program. Additionally, it is an open-sourced  server-side web-application framework which is used in web development to construct dynamic web pages.

This would also take time and energy when the process has been completed for you


## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

means that the the value can be nullable

## Question 6 (8 marks) – demonstrate your understanding of MVC

**a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm.** 

A model is the representation of information being sent to the Controller, the information within a View or the representation of domain explicit entities.

A Views is the demonstration of a model in a specific format.

A Controller is responsible for monitoring the flow of the application execution.


**b) Where should your business logic predominantly reside (Models, Views, or Controllers)?**

It should reside within the Contoller.

**c) Can you use C# code in your Views? (yes/no – and then explain)**

Yes you can, because it is a cshtml folder.

**d) Explain the MVVM design pattern used by Razor Pages**

The ‘MVVM design pattern’ is related to applications where the View and model share the same layer.