# Reading Planner

A small browser-based reading schedule calculator with an optional AI Connect chat widget.

## Run locally

Open index.html in a browser. Enter the book length, pages read, daily reading time and reading speed, then select Update plan. The calculator works without an account or network connection.

## Enable AI Connect

1. Sign in to TensorPass and create a site key at https://plan.tensorpass.app/sites.
2. In index.html, set the siteKey constant to your public site key.
3. Serve the folder on localhost, for example with `python -m http.server 8080`, and open http://localhost:8080.
4. Use the chat widget to ask for reading-habit advice. The widget loads the AI Connect package from jsDelivr and requires network access. The chat has no access to the calculator inputs.

For a deployed site, create a key for the site's domain. See https://github.com/tensorpass/aiconnect for SDK documentation.

## Checks

Run `node test.cjs` to check the schedule calculation and input handling.
