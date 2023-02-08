# Repository Guide

In order to keep the entire codebase in sync as it is developed,
we have opted to organize every service into a singular monorepo.

The top level repository folder does not contain any projects on its own
outside of various configuration files, convenience scripts, and GitHub actions.

<!-- As described in the [Development Containers section](#development-containers),
you can edit a service via its development container,
which will automatically take care of any required dependencies for you. -->

Next, we'll break down the role of each portion of the system,
what technologies it uses, and why it exists.

> This section is currently in the [Project Plan document](https://docs.google.com/document/d/1EcsoAmEUo8DS7LGOQmBP4Fj7Hs4RnHHUcwrb0x5Ec6g/edit#heading=h.7ni5k7zcz0fu), and will be expanded upon here later when the details are finalized.

TODO embed image of system diagram

## Repo Setup

TODO Talk about why the bash setup scripts exist and why devcontainers only half worked (the editor side needs ALL dependencies of every component installed for editor tooling to work)

Shellcheck linter for bash scripts

Check the gitattributes file for various settings and explanations of why they are that way

Github Wiki as a git sub module so it's easier to edit in editor and as you work (see the Contributing page "Local Copy of the Docs" section)

Markdownlint

VSCode with suggested extensions and workspace config as a middle ground

## Docker

TODO

## Frontend

TODO

Next.js (React) (Node) (Javascript)
Typescript
NPM
Mantine forms
Tailwind css
ESLint

### Updating Project Node Dependencies

TODO migrate to wiki page <https://docs.google.com/document/d/1dTPyqyJV0d6_K5R-NeKyX4dnM5PHDZGoYHW1yeD1CLU/edit>

## Backend

TODO

Python (3.8, basic types support)
pylint (linter)
yapf (auto-formatter)

We use `Pyenv` to install python on the host machine, the dev setup script will handle it for you.

We're using `Pipenv` to manage our python virtual environment and package installs because:

- We don't always want builds of the containers include the latest versions of packages, or else [stuff like this happens](https://github.com/AutomatingSciencePipeline/Monorepo/issues/129).
- We have a package that only needs to be installed on Windows (see the Pipfile for more info)

We're using it instead of `pip freeze` because that approach would need multiple freeze files (normal, windows-specific, etc).

### Updating Project Python Dependencies

TODO As described above, we're using `pipenv` to manage python dependencies. Usage info can be found [here](https://pipenv.pypa.io/en/latest/basics/#general-recommendations-version-control).

To install new python dependencies, use `pipenv install` instead of `pip install`.

The lockfile should be updated automatically when you use `pipenv install`, but in case you need to make one manually, use `pipenv lock`.

To install dev dependencies use the --dev flag Example: pipenv install --dev pytest

## Python Runner

TODO

## Java Runner

TODO

## Firebase User Data and Authentication

TODO

## MongoDB Experiment Data Storage

TODO

## Docker Swarm vs Kubernetes

TODO
