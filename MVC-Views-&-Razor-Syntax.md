# HTML Forms in Razor Views

## What is an HTML `<form>` tag?

In HTML, the `<form>` tag is used to collect and submit user input to a server. When a user clicks a submit button, the browser gathers all input values (text fields, email fields, etc.) that are **inside** the form and sends them as an HTTP request to the specified endpoint.

A basic form looks like this:

```html

<form action="/Users/Update" method="post">
    <input type="text" name="Username" />
    <button type="submit">Save</button>
</form>
```

The two most important attributes are `action` (where to send the data) and `method` (`get` or `post`).

---

## Why do inputs need to be inside the form?

Only input elements that are **children of the `<form>` tag** are included in the submitted request. If an input field sits outside the form, its value will not be sent to the server. This is why a form that only needs to pass an ID (like a delete button) can wrap just the button — there are no additional input values to capture.

---

## Using forms in ASP.NET Core Razor Views

In Razor, you typically use **Tag Helpers** instead of writing raw HTML attributes. Tag Helpers like `asp-action` and `asp-route-id` generate the correct `action` URL automatically:

```html
<form asp-action="UpdateUser" asp-route-id="@user.Id" method="post">
    <input type="text" name="Username" value="@user.Username" />
    <input type="email" name="Email" value="@user.Email" />
    <button type="submit">Save</button>
</form>
```

`asp-action` maps to the controller action method and `asp-route-id` appends the ID to the route, e.g. `/Users/UpdateUser/some-guid`.

---

## AntiForgeryToken

ASP.NET Core automatically injects a hidden anti-forgery token into forms created with Tag Helpers. On the controller side, the `[ValidateAntiForgeryToken]` attribute verifies this token to protect against **CSRF attacks** (Cross-Site Request Forgery — where a malicious site tricks a user into submitting a request they didn't intend).

```csharp
    [HttpPost, ActionName("UpdateUser")]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> UpdateUser(Guid id, UserUpdateDto dto)
    {
        if(!ModelState.IsValid)
            return RedirectToAction(nameof(Index));

        var result = await _userService.UpdateAsync(id, dto);

        if(result == null)
            return NotFound();

        return RedirectToAction(nameof(Index));
    }
```


## Forms inside table rows

Placing a `<form>` tag directly inside a `<tr>` is technically invalid HTML. Browsers will automatically move the form element out of the table while keeping its child elements in place. In practice this often still works, but the cleaner solution is to place the `<form>` outside the table and reference it from inputs and buttons using the `form` attribute:

```html
@* Outside the table *@
<form id="edit-form-@user.Id" asp-action="UpdateUser" asp-route-id="@user.Id" method="post"></form>

@* Inside the table row *@
<input type="text" name="Username" form="edit-form-@user.Id" />
<button type="submit" form="edit-form-@user.Id">Save</button>
```

The `form` attribute on an input or button links it to a form anywhere in the document by matching the form's `id`.

---

## Button types inside a form

Not every button inside a form should submit it. The `type` attribute controls this behavior:

| Type | Behavior |
|------|----------|
| `type="submit"` | Sends the form data to the server |
| `type="button"` | Does nothing by default, used for JavaScript interactions |

```html
<button type="submit" class="btn btn-success">Save</button>
<button type="button" onclick="toggleEdit('@user.Id')">Abort</button>
```

---

## Multiple forms on one page

A single page can contain multiple independent forms. Each form submits only its own data. This is useful for tables where every row has its own edit and delete action:

```html
@foreach (var user in Model)
{
    <form asp-action="UpdateUser" asp-route-id="@user.Id" method="post">
        <input type="text" name="Username" value="@user.Username" />
        <button type="submit">Save</button>
    </form>

    <form asp-action="DeleteConfirmed" asp-route-id="@user.Id" method="post">
        <button type="submit">Delete</button>
    </form>
}
```

Each form is completely independent — submitting one does not affect the others.