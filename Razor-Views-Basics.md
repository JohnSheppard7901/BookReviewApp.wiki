# What is a Razor View?

A Razor View is an HTML file with the extension `.cshtml`. It looks like a normal HTML file, but you can mix in C# code using the `@` symbol. Razor Views are responsible for displaying data to the user — they are the "V" in MVC.

---

# _Layout.cshtml — The base template

If you have built plain HTML websites before, you know that every page needs a `<!DOCTYPE html>`, a `<head>`, and a `<body>`. In ASP.NET Core MVC you don't repeat this in every file — instead there is one shared base template called `_Layout.cshtml`.

It looks like a normal HTML page:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>@ViewData["Title"] - MyApp</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
</head>
<body>
    <header>
        <!-- navbar here -->
    </header>

    <div class="container">
        @RenderBody()
    </div>

    <script src="~/lib/jquery/dist/jquery.min.js"></script>
    <script src="~/lib/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
    @await RenderSectionAsync("Scripts", required: false)
</body>
</html>
```

Everything that should be available on every page — Bootstrap, the navbar, the footer — goes here. Individual Views only contain the content that is specific to that page.

---

# @RenderBody()

`@RenderBody()` is the placeholder where the content of each individual View gets inserted. When a user navigates to `/Users`, ASP.NET Core takes `_Layout.cshtml` and inserts the content of `Users/Index.cshtml` exactly where `@RenderBody()` is.

Think of it like a picture frame — `_Layout.cshtml` is the frame, and each View is the picture inside it.

---

# @model

`@model` defines what type of data the View expects to receive from the Controller. The Controller passes data to the View, and `@model` tells Razor what that data looks like so you can access its properties.

```aspnetcorerazor
@model IEnumerable<UserResponseDto>
```

- `IEnumerable` means it is a list that can be iterated over — which is why you can use `@foreach` on it
- `UserResponseDto` is the type of each item in the list — so you know which properties are available, like `Username` or `Email`

Without `@model`, Razor would not know what properties the data has.

---

# @{ } — C# code blocks

Anything inside `@{ }` is plain C#. You can declare variables, set values, or write any logic you need:

```aspnetcorerazor
@{
    ViewData["Title"] = "Users Management";
    int totalUsers = Model.Count();
}
```

---

# ViewData

`ViewData` is a dictionary — a collection of key-value pairs — that lets you pass small pieces of data between Views and the Layout. The most common use is setting the page title:

```aspnetcorerazor
@* In the View *@
@{
    ViewData["Title"] = "Users Management";
}
```

```html
@* In _Layout.cshtml *@
<title>@ViewData["Title"] - MyApp</title>
```

You can add any key you want — `"Title"` is just a convention. The downside of `ViewData` is that it is not type-safe, meaning you always get back an `object` and may need to cast it. For passing complex data, use `@model` instead.

---

# @if and @foreach

These are normal C# statements — just with `@` in front so Razor knows it is C# and not HTML. Everything inside the curly braces is plain C# without any extra `@`:

```html
@if (Model != null && Model.Any())
{
    foreach (var user in Model)
    {
        <tr>
            <td>@user.Username</td>
        </tr>
    }
}
```

Note that `user` in `foreach (var user in Model)` is just a variable name — you could call it anything. `Model` however is always `Model` — that is how you access the data passed in via `@model`.

---

# Accessing properties — @user.Username

Once you are inside a `foreach`, you can access any property of the current item with `@`:

```aspnetcorerazor
@user.Username
@user.Email
```

The available properties depend on the DTO defined in `@model` — if `UserResponseDto` has a `Username` property, you can access it. If it doesn't, you will get a compile error.

---

# @() — Complex expressions

For simple property access, just `@` is enough. But for more complex expressions with operators, use `@()` so Razor knows where the expression starts and ends:

```aspnetcorerazor
@* Simple — no parentheses needed *@
@user.Username

@* Complex — parentheses needed *@
@(user.ReviewsDtos?.Count ?? 0)
```

- `?.` is the **null-conditional operator** — if `ReviewsDtos` is null, it returns null instead of throwing an error
- `??` is the **null-coalescing operator** — if the left side is null, use the right side instead (in this case `0`)

---

# Tag Helpers

Tag Helpers are a Razor feature that replaces hardcoded HTML attributes with automatically generated ones. Instead of manually writing URLs, you let ASP.NET Core figure out the correct path:

```html
@* Plain HTML — hardcoded, breaks if you rename a route *@
<a href="/Users/Edit/123">Edit</a>

@* Tag Helper — generated automatically, always correct *@
<a asp-controller="Users" asp-action="Edit" asp-route-id="@user.Id">Edit</a>
```

Common Tag Helpers:

- `asp-controller` — the name of the Controller
- `asp-action` — the name of the action method in the Controller
- `asp-route-id` — appends an ID to the route, e.g. `/Users/Edit/some-guid`


---

# @section Scripts

Scripts that are only needed for one specific View should not be added to `_Layout.cshtml` — that would load them on every page unnecessarily. Instead, use `@section Scripts`:

```aspnetcorerazor
@section Scripts {
    <script src="~/js/usersManagement.js"></script>
}
```

The `~/` prefix in paths like `~/js/site.js` is also handled by ASP.NET Core — it automatically resolves to the `wwwroot` folder, regardless of where the app is hosted.


In `_Layout.cshtml`, there is a placeholder that tells Razor where to insert this:

```aspnetcorerazor
@await RenderSectionAsync("Scripts", required: false)
```

This placeholder sits after jQuery and Bootstrap in the Layout. That means your script is always loaded last — which is important if your script depends on jQuery or Bootstrap being available first.

Without `@section Scripts`, your script would be inserted wherever `@RenderBody()` is — in the middle of the page — instead of at the correct position at the bottom.