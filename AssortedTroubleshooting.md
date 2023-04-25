# Assorted Troubleshooting

Here's a bunch of ctrl-f'able error messages and how we've fixed them in the past.

## Activate.ps1 bash error

VSCode terminal contains: `apps/backend/.venv/Scripts/Activate.ps1 bash: syntax error near unexpected token &`

This is caused by VSCode opening a bash terminal as its default terminal type (as configured by our workspace settings) but still trying to run the Powershell script for venv activation for some reason. It can be ignored, and worked around by opening a new terminal instance with the plus button.

## Next SWC

Container logs contains:

<!-- cspell:ignore gnux -->
```bash
glados-frontend  | info  - Using wasm build of next-swc
glados-frontend  | warn  - Attempted to load @next/swc-linux-x64-gnu, but it was not installed
glados-frontend  | warn  - Attempted to load @next/swc-linux-x64-gnux32, but it was not installed
glados-frontend  | warn  - Attempted to load @next/swc-linux-x64-musl, but it was not installed
```

This does not actively seem to break anything, but it could cause the frontend hot reloading to be slower than it could be.
It might be related to the fact that we're using a Windows host machine, and the container is Linux.

<!-- cspell:ignore caniuse -->
## browserslist: caniuse-lite is outdated

Container logs contains:

```bash
Browserslist: caniuse-lite is outdated. Please run:
glados-frontend  |   npx update-browserslist-db@latest
glados-frontend  |   Why you should do it regularly: https://github.com/browserslist/update-db#readme
```

TODO this doesn't actually update it

Run `bash dev-install.sh` to update dependencies, including the browserslist database.

TODO `npx update-browserslist-db@latest`?
