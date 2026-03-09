# Quick Start Guide - NYK Marine Task Logger

Get up and running in 5 minutes! 🚀

## For Developers

### 1. Install and Run Locally (2 minutes)

```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/nyk-marine-task-logger.git
cd nyk-marine-task-logger

# Install dependencies
npm install

# Start development server
npm run dev
```

Open http://localhost:5173 in your browser.

### 2. Test the Application

1. Enter any email address (e.g., `test@microsoft.com`)
2. Click "Sign in with Microsoft"
3. Select a task from the dropdown
4. Fill in the required fields
5. Click "Start Time"
6. Click "End Time"
7. See your logged task appear below!

---

## For Azure Deployment (10 minutes)

### Fastest Path to Production

1. **Push to GitHub:**
```bash
git add .
git commit -m "Initial commit"
git push origin main
```

2. **Create Azure Static Web App:**
   - Go to [portal.azure.com](https://portal.azure.com)
   - Search for "Static Web Apps"
   - Click "Create"
   - Connect your GitHub repository
   - Set build settings:
     - App location: `/`
     - Output location: `dist`
   - Click "Review + create"

3. **Wait for deployment:**
   - GitHub Actions will automatically build and deploy
   - Takes ~3-5 minutes
   - Your app will be live at `https://[name].azurestaticapps.net`

That's it! 🎉

---

## Common Tasks

### Export Test Data
1. Log a few tasks
2. Click "Export Logs" button
3. Open the downloaded CSV file

### Add a New Task Type
Edit `/src/app/components/TaskLogger.tsx`:
```typescript
const tasks = {
  // Add your new task here
  'new-task': {
    name: 'New Task Type',
    subTasks: ['Subtask 1', 'Subtask 2']
  },
  // ... existing tasks
};
```

### Customize Branding
Edit `/src/app/components/Login.tsx` and `/src/app/App.tsx` to change:
- Application title
- Logo
- Colors
- Company name

---

## Troubleshooting

### Port Already in Use
```bash
# Kill the process on port 5173
lsof -ti:5173 | xargs kill -9

# Or use a different port
npm run dev -- --port 3000
```

### Build Fails
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
npm run build
```

### GitHub Actions Fails
- Check you set the correct output location: `dist`
- Ensure package.json has: `"build": "vite build"`
- Verify Node.js version is 18+ in workflow

---

## Next Steps

✅ **Done with setup?** Check out [DEPLOYMENT.md](./DEPLOYMENT.md) for:
- Microsoft authentication
- Microsoft Lists integration
- Custom domains
- Production best practices

✅ **Want to customize?** See [README.md](./README.md) for:
- Project structure
- Technology stack
- Component architecture

---

## Need Help?

- 📖 Full deployment guide: [DEPLOYMENT.md](./DEPLOYMENT.md)
- 📚 Azure docs: https://learn.microsoft.com/azure/static-web-apps/
- 💬 Create an issue on GitHub
- 🔧 Check Azure deployment logs in GitHub Actions

---

**Happy logging! 🚢**
