# What is an HTML `<form>` tag?

In HTML, the `<form>` tag is used to collect and submit user input to a server. When a user clicks a submit button, the browser gathers all input values (text fields, email fields, etc.) that are **inside** the form and sends them as an HTTP request to the specified endpoint.

On a plain HTML page without any framework, a form looks like this:

```html
<form action="/login" method="post">
    <input type="text" name="username" placeholder="Username" />
    <input type="password" name="password" placeholder="Password" />
    <button type="submit">Login</button>
</form>
```

The two most important attributes are `action` (the URL endpoint the data is sent to) and `method` (`get` or `post`). When the user clicks the submit button, the browser sends an HTTP POST request to that URL and the server processes the data — no additional JavaScript is needed for this to happen.

---

# Why do inputs need to be inside the form?

Only input elements that are **children of the `<form>` tag** are included in the submitted request. If an input field sits outside the form, its value will not be sent to the server. This is why a form that only needs to pass an ID (like a delete button) can wrap just the button — there are no additional input values to capture.

---

# Using forms in ASP.NET Core Razor Views

In Razor, you typically use **Tag Helpers** instead of writing raw HTML attributes. Tag Helpers like `asp-action` and `asp-route-id` generate the correct `action` URL automatically:

```html
<form asp-action="UpdateUser" asp-route-id="@user.Id" method="post">
    <input type="text" name="Username" value="@user.Username" />
    <input type="email" name="Email" value="@user.Email" />
    <button type="submit">Save</button>
</form>
```

`asp-action` maps to the controller action method and `asp-route-id` appends the ID to the route, e.g. `/Users/UpdateUser/some-guid`.


The corresponding controller method looks like this:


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

- `ActionName("UpdateUser")` — defines the name this action is reachable under. This must match the `asp-action` value in the Razor form.

- `[ValidateAntiForgeryToken]` — ASP.NET Core automatically injects a hidden anti-forgery token into forms created with Tag Helpers. On the controller side, the `[ValidateAntiForgeryToken]` attribute verifies this token to protect against **CSRF attacks** (Cross-Site Request Forgery — where a malicious site tricks a user into submitting a request they didn't intend).


- `if (!ModelState.IsValid)` — checks whether the submitted data passes all validation rules defined on the DTO (e.g. required fields, correct format). If validation fails, the user is redirected back instead of trying to save invalid data.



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

---


# Forms outside of table rows

Placing a `<form>` tag directly inside a `<tr>` is technically invalid HTML. Browsers will automatically move the form element out of the table while keeping its child elements in place. In practice this often still works, but it can lead to unexpected behavior and is considered bad practice.

The clean solution is to place all `<form>` tags **outside the table** and link inputs and buttons back to them using the `form` attribute.

---

### Step 1 — Place the forms outside the table

After the closing `</table>` tag, add one empty form per row using a `foreach` loop. Each form gets a unique `id` based on the user's ID:

```html
@foreach (var user in Model)
{
    <form id="edit-form-@user.Id"
          asp-action="UpdateUser"
          asp-route-id="@user.Id"
          method="post"></form>

    <form id="delete-form-@user.Id"
          asp-action="DeleteConfirmed"
          asp-route-id="@user.Id"
          method="post"></form>
}
```

The forms are empty — they only define where the data should be sent. The actual inputs and buttons stay inside the table.

---

### Step 2 — Link inputs and buttons to their form

Inside the table row, add `form="edit-form-@user.Id"` to every input and the submit button. This tells the browser which form they belong to, even though they are not physically inside it:

```html
<tr id="row-edit-@user.Id">
    <th scope="row">@index</th>
    <td>
        <input type="text" name="Username" value="@user.Username"
            form="edit-form-@user.Id" />
    </td>
    <td>
        <input type="email" name="Email" value="@user.Email"
            form="edit-form-@user.Id" />
    </td>
    <td class="text-center">
        <button type="submit" form="edit-form-@user.Id">
            Save
        </button>
    </td>
</tr>
```

For the delete button, the same principle applies — no inputs needed, just the `form` attribute on the button:

```html
<button type="submit" form="delete-form-@user.Id">
    Delete
</button>
```

---

### Why does this work?

The `form` attribute accepts the `id` of any form on the page. When the user clicks a submit button, the browser looks up the form with that `id` and submits it — including all inputs that reference the same form `id`. This way inputs and buttons can sit anywhere in the HTML and still be part of a specific form.
