# NYK Marine Task Logger - Deployment Guide

## Overview

This guide provides step-by-step instructions for deploying the NYK Marine Task Logger to Azure Static Web Apps. The application is designed to track marine tasks with detailed logging capabilities.

---

## Prerequisites

Before you begin, ensure you have:

1. **Azure Account** - [Create one here](https://azure.microsoft.com/free/) if you don't have one
2. **GitHub Account** - [Sign up here](https://github.com/) if needed
3. **Node.js** (v18 or later) - [Download here](https://nodejs.org/)
4. **Git** - [Install here](https://git-scm.com/)
5. **Visual Studio Code** (recommended) - [Download here](https://code.visualstudio.com/)

---

## Option 1: Deploy to Azure Static Web Apps (Recommended)

### Step 1: Prepare Your Repository

1. **Create a GitHub Repository**
   ```bash
   # Navigate to your project directory
   cd nyk-marine-task-logger
   
   # Initialize git (if not already done)
   git init
   
   # Add all files
   git add .
   
   # Commit your changes
   git commit -m "Initial commit - NYK Marine Task Logger"
   ```

2. **Push to GitHub**
   - Go to [GitHub](https://github.com) and create a new repository
   - Name it: `nyk-marine-task-logger`
   - Don't initialize with README (you already have files)
   - Copy the repository URL
   
   ```bash
   # Add remote repository
   git remote add origin https://github.com/YOUR-USERNAME/nyk-marine-task-logger.git
   
   # Push your code
   git branch -M main
   git push -u origin main
   ```

### Step 2: Create Azure Static Web App

1. **Login to Azure Portal**
   - Go to [portal.azure.com](https://portal.azure.com)
   - Sign in with your Microsoft account

2. **Create Static Web App**
   - Click **"Create a resource"**
   - Search for **"Static Web Apps"**
   - Click **"Create"**

3. **Configure Basic Settings**
   - **Subscription**: Select your Azure subscription
   - **Resource Group**: Create new or select existing (e.g., `rg-nyk-marine`)
   - **Name**: `nyk-marine-task-logger`
   - **Plan Type**: Choose **"Free"** for development, **"Standard"** for production
   - **Region**: Choose the closest region to your users (e.g., East Asia, Southeast Asia)
   - **Deployment Source**: Select **"GitHub"**

4. **Connect to GitHub**
   - Click **"Sign in with GitHub"**
   - Authorize Azure to access your GitHub account
   - **Organization**: Select your GitHub username
   - **Repository**: Select `nyk-marine-task-logger`
   - **Branch**: Select `main`

5. **Build Configuration**
   - **Build Presets**: Select **"Custom"**
   - **App location**: `/` (root)
   - **Api location**: Leave empty (no API yet)
   - **Output location**: `dist`

6. **Review and Create**
   - Click **"Review + create"**
   - Review your settings
   - Click **"Create"**

### Step 3: Wait for Deployment

1. **Monitor Deployment**
   - Azure will automatically trigger a GitHub Actions workflow
   - Go to your GitHub repository → **Actions** tab
   - Watch the deployment progress (takes 3-5 minutes)

2. **Access Your App**
   - Once deployment is complete, go back to Azure Portal
   - Navigate to your Static Web App resource
   - Click on the **URL** (looks like: `https://[unique-name].azurestaticapps.net`)
   - Your app is now live! 🎉

---

## Option 2: Manual Build and Deploy

If you prefer manual deployment:

### Step 1: Build the Application

```bash
# Install dependencies (if not already done)
npm install

# Build the application
npm run build
```

This creates a `dist` folder with your production-ready files.

### Step 2: Deploy via Azure CLI

1. **Install Azure CLI**
   ```bash
   # Windows (using winget)
   winget install Microsoft.AzureCLI
   
   # macOS
   brew install azure-cli
   
   # Linux
   curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
   ```

2. **Login to Azure**
   ```bash
   az login
   ```

3. **Create Static Web App**
   ```bash
   # Create resource group
   az group create --name rg-nyk-marine --location eastasia
   
   # Create static web app
   az staticwebapp create \
     --name nyk-marine-task-logger \
     --resource-group rg-nyk-marine \
     --location eastasia
   ```

4. **Deploy Your Build**
   ```bash
   # Get deployment token
   az staticwebapp secrets list --name nyk-marine-task-logger --resource-group rg-nyk-marine
   
   # Use the Azure Static Web Apps CLI (install first)
   npm install -g @azure/static-web-apps-cli
   
   # Deploy
   swa deploy ./dist --deployment-token <your-deployment-token>
   ```

---

## Step 4: Configure Environment Settings (Optional)

### Custom Domain Setup

1. **In Azure Portal**
   - Navigate to your Static Web App
   - Click **"Custom domains"** in the left menu
   - Click **"Add"**
   - Choose **"Custom domain on other DNS"**

2. **Add DNS Records**
   - Add a CNAME record pointing to your Azure Static Web Apps URL
   - Example: `tasklogger.yourdomain.com` → `your-app.azurestaticapps.net`

3. **Verify and Enable**
   - Click **"Validate"** in Azure Portal
   - Once verified, it will automatically provision SSL certificate

### Authentication (Microsoft Entra ID)

For production with real Microsoft authentication:

1. **Register Application in Azure AD**
   - Go to **Azure Active Directory** → **App registrations**
   - Click **"New registration"**
   - Name: `NYK Marine Task Logger`
   - Supported account types: **"Accounts in this organizational directory only"**
   - Redirect URI: `https://your-app.azurestaticapps.net/.auth/login/aad/callback`
   - Click **"Register"**

2. **Configure Authentication**
   - Copy the **Application (client) ID**
   - Go to **Certificates & secrets** → Create a new client secret
   - Copy the secret value

3. **Update Static Web App Configuration**
   - Create `staticwebapp.config.json` in your project root:
   ```json
   {
     "auth": {
       "identityProviders": {
         "azureActiveDirectory": {
           "registration": {
             "openIdIssuer": "https://login.microsoftonline.com/YOUR-TENANT-ID",
             "clientIdSettingName": "AAD_CLIENT_ID",
             "clientSecretSettingName": "AAD_CLIENT_SECRET"
           }
         }
       }
     },
     "routes": [
       {
         "route": "/.auth/login/aad",
         "allowedRoles": ["authenticated"]
       }
     ],
     "responseOverrides": {
       "401": {
         "redirect": "/.auth/login/aad",
         "statusCode": 302
       }
     }
   }
   ```

4. **Add Application Settings**
   - In Azure Portal → Static Web App → **Configuration**
   - Add:
     - `AAD_CLIENT_ID`: Your application client ID
     - `AAD_CLIENT_SECRET`: Your client secret

---

## Step 5: Data Storage Options

### Option A: Microsoft Lists (Recommended for Microsoft 365 Users)

**Setup Microsoft List:**

1. **Create SharePoint List**
   - Go to SharePoint → Create new list
   - Name: `NYK Marine Task Logs`
   - Columns:
     - Task (Single line of text)
     - SubTask (Single line of text)
     - StartTime (Date and Time)
     - EndTime (Date and Time)
     - VesselName (Single line of text)
     - ErrorDetails (Multiple lines of text)
     - InvestigationLink (Hyperlink)
     - Checklist (Multiple lines of text)
     - UserEmail (Single line of text)

2. **Integrate with Power Automate** (for real-time sync)
   - Create a Flow triggered by form submission
   - Action: Create item in SharePoint list
   - Map fields from task logger to list columns

### Option B: Excel Online (Simple Alternative)

1. **Create Excel Workbook in OneDrive/SharePoint**
   - Name: `NYK_Marine_Task_Logs.xlsx`
   - Headers: Task | SubTask | Start Time | End Time | Duration | Vessel Name | Error Details | Investigation Link | Checklist | User Email

2. **Use Microsoft Graph API** (requires development)
   - Authenticate with Microsoft Graph
   - POST data to Excel table via API
   - Reference: [Graph API Excel docs](https://learn.microsoft.com/en-us/graph/api/resources/excel)

### Option C: Azure Cosmos DB (Enterprise Solution)

For scalable, enterprise-grade storage:

1. **Create Cosmos DB Account**
   ```bash
   az cosmosdb create \
     --name nyk-marine-db \
     --resource-group rg-nyk-marine
   ```

2. **Create Database and Container**
   - Database: `TaskLogger`
   - Container: `Logs`
   - Partition key: `/userId`

3. **Add Azure Function for API**
   - Create Azure Function App
   - Add functions for CRUD operations
   - Connect to Cosmos DB

---

## Step 6: Continuous Deployment

Every time you push to GitHub, your app automatically redeploys!

```bash
# Make changes to your code
git add .
git commit -m "Update task logger features"
git push origin main

# GitHub Actions will automatically build and deploy
```

---

## Step 7: Monitoring and Maintenance

### View Application Insights

1. **Enable Application Insights**
   - In Azure Portal → Static Web App
   - Click **"Application Insights"**
   - Click **"Enable"**

2. **Monitor Usage**
   - View page views, user sessions
   - Track errors and exceptions
   - Monitor performance metrics

### Access Logs

```bash
# View deployment logs
az staticwebapp show --name nyk-marine-task-logger --resource-group rg-nyk-marine

# Stream logs
az staticwebapp logs show --name nyk-marine-task-logger --resource-group rg-nyk-marine
```

---

## Cost Estimation

### Free Tier
- **100 GB bandwidth/month**
- **2 custom domains**
- **Free SSL certificates**
- **Good for**: Development, small teams (<100 users)

### Standard Tier ($9/month)
- **100 GB bandwidth included**
- **Unlimited custom domains**
- **Better performance**
- **Good for**: Production use, larger teams

**Note**: Data storage costs depend on your choice (Lists, Excel, Cosmos DB)

---

## Troubleshooting

### Build Fails

**Issue**: GitHub Actions workflow fails

**Solution**:
```bash
# Check build locally
npm install
npm run build

# If successful, ensure package.json has build script:
# "scripts": { "build": "vite build" }
```

### App Shows 404

**Issue**: Routes not working

**Solution**: Add `staticwebapp.config.json`:
```json
{
  "navigationFallback": {
    "rewrite": "/index.html"
  }
}
```

### Authentication Issues

**Issue**: Login doesn't work

**Solution**:
- Verify AAD app registration
- Check redirect URIs match exactly
- Ensure client secret hasn't expired

---

## Security Best Practices

1. **Never commit secrets** to GitHub
2. **Use Azure Key Vault** for storing sensitive data
3. **Enable HTTPS only** (automatic with Azure Static Web Apps)
4. **Implement role-based access** using Azure AD groups
5. **Regular security audits** of dependencies: `npm audit`

---

## Support and Resources

- **Azure Static Web Apps Docs**: https://learn.microsoft.com/azure/static-web-apps/
- **Microsoft Graph API**: https://learn.microsoft.com/graph/
- **Azure Support**: https://azure.microsoft.com/support/
- **GitHub Actions**: https://docs.github.com/actions

---

## Quick Reference Commands

```bash
# Build locally
npm run build

# Deploy using Azure CLI
swa deploy ./dist --deployment-token <token>

# View logs
az staticwebapp logs show --name nyk-marine-task-logger --resource-group rg-nyk-marine

# Update configuration
az staticwebapp appsettings set --name nyk-marine-task-logger --resource-group rg-nyk-marine --setting-names KEY=VALUE
```

---

## Next Steps

After deployment:

1. ✅ Test the application thoroughly
2. ✅ Set up Microsoft Lists or Excel integration
3. ✅ Configure real Azure AD authentication
4. ✅ Add team members to Azure AD group
5. ✅ Set up monitoring and alerts
6. ✅ Create backup strategy for logs
7. ✅ Document internal procedures for your team

---

**Congratulations! Your NYK Marine Task Logger is now deployed and ready to use! 🚢**

For questions or support, refer to the documentation links above or contact your Azure administrator.
