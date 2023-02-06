This page serves as documentation for the alpha build of Datapane 0.16.

This release provides the ability to build and serve full-stack web apps which include backend code.

This documentation is primarily intended for early adopters and launch partners, but if you would like to get started, come and say hi on [Discord](https://chat.datapane.com) or the [forums](https://forums.datapane.com), and follow the instructions below! This will eventually be merged into the documentation at https://docs.datapane.com

## Features & Changelog
- Ability to add Python functions to your apps using `dp.Function`. Functions take parameters from end-users, and return Datapane blocks (e.g. `dp.Plot`, `dp.Group`). This enables you to have fully interactive apps which run backend code.
- Ability to serve an app locally, or deploy it to third-party hosts such as GitHub Codespaces, Fly.io, and Render.
- The ability to create static apps (i.e. reports) has been retained, but moved to a separate method

## Installation

This release is not yet on pypi, but we build a wheel against master which you can install as follows:

```bash
pip install --force-reinstall "https://datapane-cdn.com/python-client-dev/datapane--py3-none-any.whl?cache-bust=1219329"
```

This release also includes large changes to the Datapane API. Although these features have been merged to master, this release is not yet compatible with Datapane Cloud. This means that you will not be able to host static reports or apps on Datapane Cloud using this build. 

## API

In previous releases of Datapane, you created a `Report` or `App`, whereas with Datapane 0.16, you create a `View`. A View is a list of Datapane blocks and can either be exported as a standalone report, or hosted as a web application. You can think of a `View` a bit like a webpage, which can either be saved as HTML, or served with forms to execute backend code.

In its simplest form, a view contains static assets, such as plots, text, and datasets, and does not require a backend server or run backend code.

For instance, the following view contains a single text block and a BigNumber component.

```python
import datapane as dp

v = dp.View(
  dp.Text("# This is some text"),
  dp.BigNumber(value=123, heading="My stats")
)
```

This view can be served as a web application, which can be hosted on your local machine:

```python
dp.serve(v)
```

Alternatively, as it does not yet contain any backend logic, you can export it to a standalone HTML report, as you would in previous versions of Datapane.

```python
dp.save_report(v, path="report.html")
```

### Adding backend functions 
With 0.16, Datapane introduces is the ability to add backend code to your views in order to build apps. This is enabled by a new block type, `dp.Function`, which appears in your view as a form. 

When creating your app, you typically provide `dp.Function` with three parameters:

- The input controls you would like in the form (e.g. a dropdown, a text input, a slider). These become the parameters which are sent to your function, and also are shown to the end-user in a form when they view your app.
- A Python function which is run when the user submits the form. This function takes the form's controls as parameters and must return a compatible object which can be inserted into the report. This is either a datapane block (such as `dp.Group`, or an object which datapane knows how to display, such as a pandas DataFrame or a plot.
- The "target" where you would like to insert the results of your function. When your function returns a block, datapane will place it in your view. This target tells datapane where to place this object.

### Hello world

In the following example, we have a view with a `Function` block in. This Function block exposes a single control -- a TextBox -- to the user, and calls the Python function `f` when the user submits the form. 

The value of this textbox is passed into this function in the `params` dictionary. As we have given the TextBox control the name `first_name`, the value of the user's text will be available in `params['first_name']`. 

This function returns a text block with the value of the `first_name` parameter. Additionally, we are specifying that we want this text to replace the block below it which has the `name` of "xyz".

Because our view has a function it, we have to serve it using a web-server, using `dp.serve`, as opposed to exporting it as a report. When we run this, Datapane sets up a local server and gives us the URL.

```python 
def f(params):
    first_name = params["first_name"]
    return dp.Text(f"Hello, {first_name}!")

controls = dp.Controls(dp.TextBox("first_name"))

v = dp.View(
    dp.Function(f, target="xyz", controls=controls),
    dp.Text("Your name will appear here!", name="xyz")
)

dp.serve(v)
```