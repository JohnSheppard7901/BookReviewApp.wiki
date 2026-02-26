# What is Selenium?

Selenium is an open-source framework for automating test for web applications. It allows developers and testers to control web browsers, simulating user actions like clicking buttons, filling forms, navigating pages, and verifying content. For ASP.NET applications, Selenium works externally, interacting with the frontend through a real browser. This means it tests the application from a user's perspective, covering the views and how controller actions and services affect the interface. Selenium is mainly used for end-to-end and UI testing. It does not test individual service classes, isolated controller methods, or database logic—these are usually tested with frameworks like xUnit or NUnit.

# What Does It Test?

Selenium primarily focuses on testing the parts of a web application that a user interacts with. Typical test areas include:

- **Views / Frontend:** Ensures pages, forms, and buttons display and behave correctly.
- **Controller actions indirectly:** Verifies that actions produce the expected results via the UI.
- **Complete workflows:** Tests end-to-end processes like login, form submission, and navigation.
- **Responsiveness:** Can adjust browser size to simulate desktop, tablet, and mobile views, checking that elements are visible and not overlapping.
- **Optional accessibility checks:** When combined with tools like axe-core, Selenium can help detect accessibility issues such as missing ARIA labels, contrast problems, and WCAG violations.



# Setup for an ASP.NET Application

To use Selenium you create a separate test project in Visual Studio rather than integrating Selenium directly into the application.

### 1. Create a Test Project

1. Open **Visual Studio**.
2. Create a new project. Choose a test project type, such as **xUnit Test Project** or **NUnit Test Project** (C#).  
   - Example name: `AspNetSeleniumTests`
3. Install the required NuGet packages:
   - `Selenium.WebDriver` – Controls the browser
   - `Selenium.WebDriver.ChromeDriver` – Supports Chrome
   - Optional: `Selenium.Support` – Adds helper functions and extensions




### 2. Write a Test

The Selenium test project operates independently but interacts with the running ASP.NET application. You can navigate to pages, perform actions, and verify results. For example, a simple login test:

```csharp
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;

// Start Chrome browser
var driver = new ChromeDriver();

// Navigate to the application
driver.Navigate().GoToUrl("https://localhost:5001");

// Perform login
driver.FindElement(By.Id("Username")).SendKeys("testuser");
driver.FindElement(By.Id("Password")).SendKeys("password");
driver.FindElement(By.Id("Login")).Click();

// Optional: verify dashboard appears
var dashboard = driver.FindElement(By.Id("Dashboard"));
Console.WriteLine(dashboard.Displayed);
```

### 3. Run the Test

* Make sure your ASP.NET application is running locally (`dotnet run`) or on a test server.

* Run the test project from Visual Studio by selecting `Run Tests`.

* Selenium will automatically open the browser, perform the actions, and report results.

---

# CI/CD Integration

The Selenium test project can be integrated into a CI/CD pipeline to automatically run tests on each build or deployment. This ensures that changes to the ASP.NET application do not break functionality. Common CI/CD systems include Azure DevOps, GitHub Actions, GitLab CI, and Jenkins. In practice, the pipeline executes the following steps:

1. Build the ASP.NET application.
2. Start the application on a test server or locally.
3. Run the Selenium test project via command line (e.g., `dotnet test` for xUnit/NUnit).
4. Report test results and fail the build if any tests fail.

This setup enables automated regression testing and provides fast feedback on application quality.