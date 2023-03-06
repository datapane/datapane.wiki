# 👋 Welcome the alpha build of Datapane 0.16!

Come and say hi on [Discord](https://chat.datapane.com) or the [forums](https://forum.datapane.com), and follow the instructions below. This will eventually be merged into the documentation at https://docs.datapane.com.

## 0.16 is released!

The docs on this page relate to earlier builds of Datapane, and are no longer correct.

Please go to the [official documentation](https://docs.datapane.com/) for current docs.

## Features & Changelog

Datapane 0.16 provides the ability to build and serve full-stack data apps which include backend code.

- Ability to add Python functions to your apps using `dp.Function`. Functions take parameters from end-users, and return Datapane blocks (e.g. `dp.Plot`, `dp.Group`).
- Ability to serve an app locally, or deploy it to third-party hosts such as GitHub Codespaces, Fly.io, and Render.
- The ability to save reports has been retained, but moved to a separate method

## Installation

This release is not yet on pypi, but we build a wheel against master which you can install as follows:

```bash
pip install --force-reinstall --no-deps "https://datapane-cdn.com/python-client/dev/datapane--py3-none-any.whl"
pip install -U "https://datapane-cdn.com/python-client/dev/datapane--py3-none-any.whl"
```

Want to try the new features but don't have time to get up and running locally? Check out our pre-configured GitHub Codespace:

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://github.com/codespaces/new?hide_repo_select=true&ref=codespace-shahinrostami-cuddly-acorn-pj9grq544pxhrjp7&repo=598140720&machine=standardLinux32gb&devcontainer_path=.devcontainer%2Fdevcontainer.json&location=EastUs
)

This release also includes large changes to the Datapane API. Although these features have been merged to master, this release is not yet compatible with Datapane Cloud. **This means that you will not be able to host static reports or apps on Datapane Cloud using this build**.

## Concepts

### Creating a `View`

In previous releases of Datapane, you created a `Report` or `App`, whereas, with Datapane 0.16, you create a `View`.

A `View` is a list of Datapane blocks, and can be exported as a standalone report or served as a web app. You can think of a `View` like a regular webpage, which can either be saved as a standalone HTML file, served as a static site with no backend code (i.e. on GitHub pages), or served from a web server which includes backend logic through forms/API calls.

This means that, in its simplest form, a `View` just contains static assets, such as plots, text, and datasets, and does not require a backend server.

For instance, the following view contains a single text block and a BigNumber component.

```python
import datapane as dp

v = dp.View(
  dp.Text("# This is some text"),
  dp.BigNumber(value=123, heading="My stats")
)
```

<img width="401" alt="Screenshot 2023-02-07 at 09 25 48" src="https://user-images.githubusercontent.com/15690380/217204871-da4a5724-95e8-4632-aa34-ecf2349090e6.png">

As it does not yet contain any backend logic, you can export it to a standalone HTML report, as you would in previous versions of Datapane.

```python
dp.save_report(v, path="report.html")
```

### Adding backend functions
With 0.16, Datapane introduces is the ability to add backend code to your views in order to build apps. This is enabled by a new block type, `dp.Function`, which appears in your app as a form like this one:

<img src='https://user-images.githubusercontent.com/3541695/216985720-034fc59b-a30c-4078-b3cd-ff93058fac54.png' width="50%"></img>

When creating your app, you typically provide `dp.Function` with three parameters:

- The input controls you would like in the form (e.g. a dropdown, a text input, a slider).
- A Python function which is run when the user submits the form. This function takes the form's controls as parameters and must return a compatible object which can be inserted into the report. This is either a Datapane block (such as `dp.Group`), or an object which Datapane knows how to display, such as a pandas DataFrame or a plot.
- The "target" where you would like to insert the results of your function. When your function returns a block, Datapane will place it in your view. This target tells Datapane where to place this object.

## Examples

### Hello world

In the following example, we have a view with a `Function` block which exposes a form with a single control (a text box) to the app's viewer, and calls the Python function `f` when the viewer submits the form.

The value of this textbox is passed into this function in the `params` dictionary. As we have given the `dp.TextBox` control the name `first_name`, the value of the user's text will be available in `params['first_name']`. This function returns a text block with the value of the `first_name` parameter.

Our target parameter then specifies that we want this text to _replace_ the block in the view which has the `name` of "xyz".

```python
import datapane as dp

def f(params):
    first_name = params["first_name"]
    return dp.Text(f"Hello, {first_name}!")

controls = dp.Controls(dp.TextBox("first_name"))

v = dp.View(
    dp.Function(f, target="xyz", controls=controls),
    dp.Text("Your name will appear here!", name="xyz"),
)

dp.serve(v)
```

Because our view has a `dp.Function` block, we serve it using `dp.serve`, as opposed to exporting it as a report. When we run this, Datapane sets up a local server and returns us the URL. Note that in the following example, we are serving this directly from a Jupyter Notebook.

<img width="846" alt="image" src="https://user-images.githubusercontent.com/3541695/216987069-5dd9d0b0-95b5-4bfc-a663-a85d36f33ee8.png">
<img width="937" alt="image" src="https://user-images.githubusercontent.com/3541695/216991172-e8a31874-f714-484f-ab74-45ad672d13a4.png">

## An interactive plotting app

Let's take a slightly more useful application. 

```python
import altair as alt
from vega_datasets import data
import datapane as dp
import pandas as pd
import seaborn as sns
cm = sns.light_palette("green", as_cmap=True)

df = pd.DataFrame(data.iris())

def make_plot(params):
    return [alt.Chart(df).mark_point().encode(x=params['x'], y=params['y'], color='species'), df]
    
view = dp.View(
    dp.Select(
        dp.Group(
            dp.Function(
                make_plot,
                controls=dp.Controls(
                  dp.Choice(options=list(df.columns), name='x'), 
                  dp.Choice(options=list(df.columns), name='y')
                 ),
                target="replace_me"
            ),
            dp.Text("This will be replaced", name='replace_me'),
            label="Interactive function",
        ),
        dp.Group(
            "# Dataset information",
            df.describe(),
            dp.Table(df.style.background_gradient(cmap=cm)),
            label='Dataset information'
        )
    )
)

dp.serve(view)
```

If we take a look at what is going on here:

- We have a single Python function, `make_plot`. This takes some a `params` dictionary with `x` and `y` axes to plot, and returns a plot and a pandas DataFrame in a list.
- We have a `View`, where we are creating two pages using the `dp.Select` block. The second page ("Dataset information") has some static tables which are creating when first run our app. These will not be recomputed when users load the app or run the function.
- Inside the first page, we have a `dp.Function` which exposes two multi-selects. These allow the user to choose the column for the `x` axis and the column for the `y` axis of the plot. When the `dp.Function` block is submitted by the viewer of the app, it will call `make_plot`, and insert the result below.

If we run our app, we can see we've created an extremely rudimentary exploratory data analysis tool!

<img width="1062" alt="image" src="https://user-images.githubusercontent.com/3541695/217344000-793ab6e5-e834-48bf-85c5-3d559a550653.png">

## API Reference

### Python functions

A compatible Python function essentially needs to take a `params` argument, which is a dict containing all the controls and must return Datapane blocks. This can be any Python function, including lambdas.
 
There are several features here to assist building an app:

* The function can actually return any DP Block, or native type supported by DP, or a list of them rather than requiring returning a View
* We support automatic param unpacking, so if the function has an arg called `name`, and the param dict also has a field called `name`, we will pop it out of the dict and pass it in via the specific arg instead
* Functions can have an (optional) parameter called `state`, which if present, contains a mutable `dict` which is stored on a per-user (/session) basis across all functions
* Functions can themselves return `Function` blocks, allowing for recursive nesting of dynamic interactivity based on previous behaviour

## `dp.Function` Options

The function block itself has several options that can be passed, in addition to the function and controls parameters already described. ]

```python
def __init__(
    self,
    function: t.Callable[..., View],
    target: t.Union[BlockId, TargetMode],
    controls: Controls,
    name: BlockId = None,
    label: t.Optional[str] = None,
    swap: Swap = Swap.REPLACE,
    trigger: Trigger = Trigger.SUBMIT,
    # function params - wrap around @dp.function
    cache: bool = False,
    submit_label: str = "Go",
    timer: int = 30,
):
```

`target` - the name of a block where the View output generated by running the function will be placed
`TargetMode` provides Target helpers like,
* `Self` - replaces the current block
* `Below` - places the results directly below the controls
* `Side` - places the results by the side of the controls
`swap` - the mechanism to replace the referenced block, one of,
* `REPLACE` - replace the current block entirely (similar to outerHTML)
* `INNER` - if the block is a Container Block (i.e. Select or Group), then replace the contents of it (similar to innerHTML)
* `PREPEND` - if the block is a Container Block (i.e. Select or Group), then insert the output at the start of the container
* `APPEND` - if the block is a Container Block (i.e. Select or Group), then append the output to the end of the container
`trigger` - how the user submits the controls / calls the function, one of
* `submit` - a button the user must click (`submit_label` can be used to modify the text of button)
* `schedule` - submit the controls on a automatic timer schedule (the `timer` parameter is used to set the refresh period in seconds)
`cache` - a hint provided by the developer that the output can be cached (this is a hint that may be disabled depending on certain heuristics, however already results in at least a 3x speedup on trivial functions)

### Controls

You can expose the following controls to your users using `dp.Function`.

```python
controls = dp.Controls(
    dp.TextBox("name", "Enter your name", default="Joe Bloggs"),
    dp.Switch("pythonista", "Python or Ruby?"),
    dp.Range("age", default=20, min=1, max=120, step=1),
    dp.Choice("choice", default="hello", options=["hello", "world"]),
    dp.MultiChoice("multichoice", default=["a"], options=["a", "b", "c", "d"]),
    dp.Tags("tags", label="Add multiple entries", default=["a"]),
    dp.Date("date", label="Which date?", default=datetime.date.today()),
    dp.Time("time", label="Which time?"),
    dp.DateTime("datetime", label="Which date and time?", default=datetime.datetime.now()),
    dp.File("file", label="Upload a File")
)
```

## Hosting 

Datapane makes it easy to host apps yourself.

### Fly.io

[Fly.io](https://fly.io/) provides a simple way to build and deploy your app.

To get started, you'll need:
- [A Fly account](https://fly.io/app/sign-up)
- [flyctl installed](https://fly.io/docs/hands-on/install-flyctl/)
- one of:
  - a `requirements.txt` for `pip` dependencies
  - TODO: support Conda
- a Dockerfile
  - you can generate this with `datapane app generate dockerfile`

Once done, you can deploy your app with the following commands:

```bash
flyctl launch --remote-only --build-only
# Deploy your app
flyctl deploy --remote-only -e 'PORT=8080'
flyctl config save
```

This should:

- generate a `fly.toml` file
- push and build your app on their servers
- provide you with a URL to access your App


### Render

[Render](https://render.com/) provides a simple way to build and deploy your projects from a git repository.

To get started, you'll need:
- [A Render account](https://render.com/)
- Your source code in a git repository
- a `requirements.txt` for `pip` dependencies
- a `Dockerfile`
  - you can generate this with `datapane app generate dockerfile`

Once done, you can setup a deployment from the [dashboard](https://dashboard.render.com/select-repo?type=web):
- Create a new Web Service
- Select your repository
- Name your service
- click `Create` (at the end of the page)

This will start building your App, then deploy it.
Once complete, you'll be able to find the URL in the Dashboard.

### webapp.io
[webapp.io](https://webapp.io/) recently introduced Hosting support for backends.

To get started, you'll need:
- [A webapp.io account](https://webapp.io/)
- Your source code in a git repository
- a `requirements.txt` for `pip` dependencies
- a `Dockerfile`
  - you can generate this with `datapane app generate dockerfile`

Once ready, head over to the [Dashboard](https://webapp.io/dashboard)
If you're presented with the Dashboard, press `New Installation` in the sidebar to access the install wizard.

Follow the wizard, making these changes:
- Select `Docker` as your Framework
- Update the `Layerfile`, changing:
  - _(old)_ from: `RUN docker run -d -p 80:80 image`
  - _(new)_ to: `RUN docker run -d -p 80:80 --env 'PORT=80' image`
