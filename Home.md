# ASP.NET Web Applications

This is a Live Currency exchange application. The Currency Exchange data refreshes every 10 minutes. 
This data is pulled from [this website](https://exchangeratesapi.io/?utm_source=apilayer_home&utm_medium=Direct&utm_campaign=apilayer_home_products) with the help of an Api Key. 
This application offers live currency exchange data for 178 unique currencies.


Logbook 1 (Unit 2)
<hr />

# Task 1 (4 marks)

_Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. Make sure that your form can only accept a valid email address and displays a suitable error message if no name is entered._

**[Application code can be found here.](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/tree/main/CurrencyConverter/CurrencyConverter)**

## Screenshots for Task 1:

### Index Page - User is asked to input Name and Email Address

![1](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/blob/main/ScreenShots/Plain_View_Task1.png)

### Index Page - Input Validation: Both fields are required

![1](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/blob/main/ScreenShots/Validation_All_Task1.png)

### Index Page - Input Validation: Both fields must meet a format

![1](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/blob/main/ScreenShots/Validation_All2_Task1.png)

### Index Page - The Name of the user is displayed on screen. (And redirected to Currency Converter App)

![1](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/blob/main/ScreenShots/Currency_Converter_Display_Name.png)

<hr />

# Task 2 (4 marks)

_Implement a simple currency convertor script using Razor Pages. You may hard-code the exchange rate into the script._

[Application code can be found here.](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/tree/main/CurrencyConverter/CurrencyConverter)

### Currency Converter Page - The name of the user is displayed on screen, and it is asked for an input.

![1](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/blob/main/ScreenShots/Currency_Converter_Display_Name.png)

### Currency Converter Page - The user can choose from 178 unique Currencies.

![1](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/blob/main/ScreenShots/Currency_Converter_Currency_List.png)

### Currency Converter Page - Validation: Amount is Required.

![1](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/blob/main/ScreenShots/Currency_Converter_Validate_Amount.png)

### Currency Converter Page - Validation: Amount must be a number (greater than 1)

![1](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/blob/main/ScreenShots/Currency_Converter_Validate_Amount2.png)

### Currency Converter Page - Validation: The Base Currency and Exchange Currency cannot be the same.

![1](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/blob/main/ScreenShots/Currency_Converter_Validate_Amount3.png)

### Currency Converter Page - Result: Return and display live currency exchange.

![1](https://github.com/BNU-550/asp-razor-currencyconverter-andreicruceru95/blob/main/ScreenShots/Currency_Converter_Return.png)

<hr />

# Question 3 (2 markS)

_Explain the difference between client-side code and server-side code._

Client-Side Code - also known as Front End, refers to code that is interpreted by an end user device (client). This code can be used to make interactive web pages, send/request data from a server, interact with local and temporary storage, and other actions. 
Some of the most popular languages for client-side programming are:
<ul>
<li>JavaScript</li>
<li>AJAX</li>
<li>jQuery</li>
<li>VBScript</li>
</ul>

Server-Side Code - also known as Back End, refers to code that generates content for the web pages. 
Client Side and Server Side communicates using the Hypertext Transfer Protocol (HTTP). When you complete an action on a web page, such as clicking a link or submitting a form, the browser sends an HTTP request to the target server. The server will process the request and reply to the browser with an HTTP response message that contains a status line to indicate whether the request succeeded.
Some of the most popular programing languages for Server - Side are:
<ul>
<li>PHP</li>
<li>Java</li>
<li>Python</li>
<li>Ruby on Rails</li>
<li>C#</li>
</ul>

<hr />

# Question 4 (2 marks)
_What is the purpose of a database in a web application?_

Web application can use databases to read, write, search data upon web requests from users. Databases will automatically update web pages and eliminate the need to manually update the html code on individual pages. They also enforce data integrity by ensuring that data is collected and presented using a consistent format. 
In addition, databases can be used to grand and limit access to data based on user roles, region, account type or other criteria.

<hr />

# Question 5 (4 marks)
_Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)_


Similarities:
Both Web Forms and Razon Pages are Microsoft Technologies for creating fast and reliable web applications. They are both built on the ASP.NET Framework and therefore can support any programming language supported by the .NET Framework. The 2 are also part of the System.Web namespace.
The backend of these technologies consists of 'models' also known as classes which sends and receive data using functions. Requests are made using an IIS and ASP.NET request Pipeline, sending response to the client in the form of HTML. 
The Client-Side consists of a combination of HTML and Server-Side code working together to display object data in HTML format. Both technologies integrate with CSS and JavaScript, allowing them to work on most browser versions.

Differences:
Web Forms require uses server control for almost every action of the page, unlike Razor Pages which makes use of 2 main functions to handle HTTP Requests: OnGet() and OnPost().
Razor Pages uses a separate design model, giving a more organised codebase and more control on the code. Web forms has no separation of concerns, and views are tightly coupled with backend models. Razor uses URL routing, while web forms is using file-based routing. 
Razor Pages makes use of the Razor Engine, offering both the power of MVC and the simplicity of Razor Engine. The Razor syntax is smarter unlike the verbose Web Forms syntax.
The Model binding in Razor Pages consist of a simple decoration [BindProperty] to the required object. Web Forms however associate an entity type with a data bound control.
Server controls are exclusive to Web forms. The closest thing Razor Pages offer are _Tag Helpers_ - used to automate the generation of HTML. These tag helpers can be used to facilitate the two-way binding of data. 

Although both Web Forms and Razor Pages are separate of each other and very used today, Razor Pages was created as a better, easier way of creating Web Applications. Razor Pages and MVC pattern are great for the development of large-size applications due to its separation of concerns. This allows better maintainability and reusability, but also faster development process. Razor Pages supports the use of Asynchronous method invocation to increase application performance. Since the release of .NET Core 4.0, the framework has no Windows dependency and therefore Razor Pages can be used to create Cross-Platform Application. 
Razor Pages and .NET CORE is continuously being updated, while Web Forms is no longer an option for development since .NET 5. Web Forms is supported as a legacy product and since is now an official Windows System component, its support life is tied up to the life of Windows 10 (at least until 2025).
Therefore, Razor Pages is a more appropriate technology for modern Web Applications.

References: 


* [Verma A - Benefit of using MVC](https://www.geeksforgeeks.org/benefit-of-using-mvc/)
* [Sachin Kalia - Similarities and Dissimilarities between MVC and Web Forms](https://www.c-sharpcorner.com/UploadFile/97fc7a/similarities-and-dissimilarities-between-mvc-and-web-forms/)
* [Kishan Choudhary - Difference between MVC and Web Forms](https://www.c-sharpcorner.com/article/difference-between-mvc-and-web-forms/)
* [Jet Brains - Basics of Razor Pages](https://www.jetbrains.com/dotnet/guide/tutorials/basics/razor-pages/)
* [Matthew MacDonald - Did ASP NET Web Forms need to die](https://medium.com/young-coder/did-asp-net-web-forms-need-to-die-4b7bce958aaa)
* [Mike Brind - Razor Pages: the Natural Successor to Web Forms](https://www.telerik.com/blogs/razor-pages-the-natural-successor-to-web-forms)
