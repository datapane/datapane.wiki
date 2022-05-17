# Welcome to our Roadmap!

We would love your feedback. Please leave any comments below on what you need.

## 📣 Now 
*Things we are currently betting on and implementing.*

<h3> Self-service billing  <img src='https://img.shields.io/badge/Datapane-Cloud-58b4d0'> </h2>

People using Datapane in a business context need different features from individuals who are sharing publicly, and the way we've solved this so far is manually deploy custom workspaces which have different feature sets from datapane.com. Thanks to our early customers, this side of the product has amassed tons of killer functionality for businesses (e.g. authentication, apps, projects, styling), which anyone who won't go through a "Book a demo" process are locked out of. 

It's also bad for us to have enterprise sales as the default path. The process of speaking to every customer and deploying them a custom instance is time-intensive; even outside of the pure deployment and setup, we end up spending weeks doing lots of demos and it usually takes more than a month to go from first contact to them actually using the product, which has a lot of opportunity for drop-off. 

With this in mind, we are moving all functionality to Datapane.com, where a user will be able to sign-up and become a customer without us being involved, and at a lower price-point.

**Estimated release date: June, 2022**

<h3> Report Renderer Rewrite <img src='https://img.shields.io/badge/Datapane-Framework-199488'></h2>

Up until now, our local report code has not been fully open-source, as we shipped a compiled and minified bundle of report renderer. We are open-sourcing the entire report renderer code, which has been ported from React to Vue.js.

**Estimated release date: May, 2022**

## 🔜 Later
*Future features we might work on, but have not yet been bet on.*

<h3> Functions and Apps <img src='https://img.shields.io/badge/Datapane-Cloud-58b4d0'> <img src='https://img.shields.io/badge/Datapane-Framework-199488'> </h3>

Data scientists often need to add interactivity to reports which can not be accomplished using only client-side Javascript.

Datapane Teams currently has [support for building apps](https://docs.datapane.com/datapane-teams/script-and-jupyter-deployment), but the existing running model is quite constrained. In the current model, a user defines an input schema in YAML and deploys a Jupyter Notebook or Python script which uploads a single report. Parameters exist outside of the report, and we automatically generate a form from them which can be run in the web-browser to generate new reports dynamically. Due to the architecture (which relies on Docker and Kubernetes), this is currently unavailable on the open-source library, and it is a priority for us to add a running and app story to the open-source framework.

Exactly how we improve running is currently at the [raw idea](https://basecamp.com/shapeup/1.2-chapter-03) stage, but it is important enough that we have a large appetite to commit time to it. We are currently experimenting with new architectures which would bring dynamic parameters into reports themselves. In this model, you could add Python functions directly to a report in order to render dynamic components, exposed to end-users as inline web-forms. As part of this, we have been exploring front-end platforms like Next/Nuxt.JS, which have some great inspiration for a nice DX for deploying backend functions.

```
