This page serves as documentation for the alpha build of Datapane 0.16.

This build includes the ability to build and serve full-stack web apps with backend code. This documentation is primarily intended for early adopters and launch partners, but if you would like to get started, come and say hi on [Discord](https://chat.datapane.com) or the [forums](https://forums.datapane.com), and follow the instructions below!

This will eventually be merged into the documentation at https://docs.datapane.com

**Warning**: Although these features have been merged to master, this release is not yet compatible with Datapane Cloud. This means that you will not be able to host static reports or apps on Datapane Cloud using this build. 

## Features & Changelog
- Ability to add Python functions to your apps using `dp.Function`. Functions take parameters from end-users, and return Datapane blocks (e.g. `dp.Plot`, `dp.Group`) This enables you to have fully interactive apps which run code.
- Ability to serve an app locally, or deploy it to a third-party host such as GitHub Codespaces, Fly.io, Render, etc.
- The ability to create static apps (i.e. reports) has been retained, but moved to a separate method

## Installation

This release is not yet on pypi, but we build a wheel against master which you can install as follows:

```bash
pip install --force-reinstall "https://datapane-cdn.com/python-client-dev/datapane--py3-none-any.whl?cache-bust=1219329"
```

This release includes the  to create and host data apps which run code, and also includes large changes to the Datapane API.

## 