# Deploying a static page to Surge

[Español](README.md) | **English**

This exercise uses GitHub Actions to deploy an HTML page to Surge. The styles and animations are included in `index.html`, so the workflow publishes the files directly without a build step.

## Local preview

Open `index.html` in a browser. The **Simple Website** heading fades in with a gradient, followed by a second line of text. The page loads the Poppins font from Google Fonts.

## How deployment works

The [GitHub Actions workflow](.github/workflows/main.yml) runs on each `push` to `main` or `master`. The `deploy` job runs on Ubuntu and follows these steps.

1. Checks out the repository.
2. Sets up Node.js 18 and installs the Surge command-line tool.
3. Uploads the entire working directory (`./`) to the domain specified by `SURGE_DOMAIN` and authenticates with `SURGE_TOKEN`. Both values come from GitHub Actions secrets.

The workflow has no path filters. Even a change to the README alone can trigger a deployment. To check the result of a run, open **Actions**, select **Deploy to Surge.sh** and review the last step of the `deploy` job.
