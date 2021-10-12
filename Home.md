# ASP.NET Web Applications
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


# Question 5 (4 marks)
_Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)_

[INSERT ANSWER HERE]

ASP.NET was released 2 decades ago by Microsoft as the best web framework at the time. Compared to the 