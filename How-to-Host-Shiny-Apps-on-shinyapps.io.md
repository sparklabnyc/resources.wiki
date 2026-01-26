# How to Host Shiny Apps on shinyapps.io

This guide explains how to deploy Shiny applications to the lab's shinyapps.io account (`sparklabnyc`).

**Important**: All lab Shiny apps should be deployed to the lab account instead of individual accounts.

## Prerequisite

* R and RStudio installed
* The `rsconnect` package installed: `install.packages("rsconnect")`
* Access to the alb shinyapp.io account credentials (token and secret, please ask me for this when needed)
* Your Shiny app files ready to deploy 

## Deployment Steps

### Step 1: Set up account connection (one-time step):

Run this in your R console to connect to the lab account: 

```
rsconnect::setAccountInfo(
  name = "sparklabnyc",
  token = "TOKEN",     # Replace with actual token from lab admin
  secret = "SECRET"    # Replace with actual secret from lab admin
)
```

**Note:** You only need to do this once per computer. The credentials are saved for future deployments.

### Step 2: Deploy the app:

```
rsconnect::deployApp(
  appDir = ".",                                # Current directory (or path to your app folder)
  appPrimaryDoc = "app.R",                     # Main app file name
  appName = "YOUR_APP_NAME",                   # URL slug (becomes sparklabnyc.shinyapps.io/YOUR_APP_NAME)
  appTitle = "Your App Title",                 # Display title
  account = "sparklabnyc",                     # ALWAYS use the lab account
  forceUpdate = TRUE                           # Force update if app already exists
)
```

**Example deployment:**

```
rsconnect::deployApp(
  appDir = "./shiny_app",
  appPrimaryDoc = "app_optimized_v5.R",
  appName = "G-TROPIC_2024",
  appTitle = "Global Tropical Cyclone Events of 2024",
  account = "sparklabnyc",
  forceUpdate = TRUE
)
```

### Step 3: Verify deployment

After deployment completes, your app will be live at:

```
https://sparklabnyc.shinyapps.io/YOUR_APP_NAME/
```

For example: `https:://sparklabnyc.shinyapps.io/G-TROPIC_2024/`

### Best Practices:

1. **Test locally first:** Always run your app locally with `shiny::runApp()` before deploying
2. ** Use the lab account**
3. **Check file paths:** Use relative paths (e.g., `"data/files.rds"`) instead of absolute paths
4. **Minimize file sizes**: Large data files can slow deployment or reach maximum memory, always preprocess and compress data files before deployment
5. **Document dependencies**: Makes sure all required packages are loaded in your app.

