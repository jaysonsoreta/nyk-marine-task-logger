# Deployment Checklist - NYK Marine Task Logger

Use this checklist to ensure a smooth deployment process.

## Pre-Deployment

### ✅ Development
- [ ] Application builds successfully (`npm run build`)
- [ ] All features tested locally
- [ ] No console errors in browser
- [ ] Responsive design verified on mobile/tablet/desktop
- [ ] Export functionality tested
- [ ] Task logging works for all task types

### ✅ Repository Setup
- [ ] Code committed to Git
- [ ] Repository created on GitHub
- [ ] Code pushed to GitHub (`git push origin main`)
- [ ] README.md updated with project-specific information
- [ ] .gitignore includes node_modules and .env files

## Azure Setup

### ✅ Azure Account
- [ ] Azure account created and verified
- [ ] Active subscription available
- [ ] Billing information configured (if using paid tier)

### ✅ Azure Static Web App Creation
- [ ] Resource group created (or existing one selected)
- [ ] Static Web App resource created
- [ ] App name is unique and descriptive
- [ ] Region selected (closest to users)
- [ ] GitHub repository connected
- [ ] Correct branch selected (main/master)

### ✅ Build Configuration
- [ ] App location set to: `/`
- [ ] Output location set to: `dist`
- [ ] API location left empty (or configured if needed)
- [ ] staticwebapp.config.json file present in repository

## Initial Deployment

### ✅ GitHub Actions
- [ ] Workflow file exists: `.github/workflows/azure-static-web-apps.yml`
- [ ] Workflow triggered automatically after Azure setup
- [ ] Build step completes successfully
- [ ] Deploy step completes successfully
- [ ] No errors in GitHub Actions logs

### ✅ Application Access
- [ ] App URL accessible (https://[name].azurestaticapps.net)
- [ ] Home page loads correctly
- [ ] No 404 errors on refresh
- [ ] Static assets (CSS, JS) loading properly
- [ ] Favicon appears

## Testing in Production

### ✅ Functionality Testing
- [ ] Login page displays correctly
- [ ] Can "login" with test email
- [ ] Task selection dropdown works
- [ ] All task types selectable
- [ ] Sub-tasks appear when applicable
- [ ] Form fields appear based on task selection
- [ ] Start Time button works
- [ ] End Time button works
- [ ] Task appears in Recent Logs
- [ ] Export Logs button works
- [ ] Downloaded CSV contains correct data
- [ ] Logout works correctly

### ✅ Browser Testing
- [ ] Chrome - Desktop
- [ ] Firefox - Desktop
- [ ] Safari - Desktop
- [ ] Edge - Desktop
- [ ] Chrome - Mobile
- [ ] Safari - Mobile (iOS)

## Optional Enhancements

### ✅ Custom Domain (Optional)
- [ ] Domain name purchased
- [ ] DNS provider accessible
- [ ] CNAME record added to DNS
- [ ] Custom domain added in Azure Portal
- [ ] Domain verified
- [ ] SSL certificate provisioned automatically
- [ ] App accessible via custom domain

### ✅ Microsoft Authentication (Recommended for Production)
- [ ] Azure AD app registration created
- [ ] Client ID obtained
- [ ] Client secret created and saved securely
- [ ] Redirect URIs configured
- [ ] staticwebapp.config.json updated with auth settings
- [ ] Application settings added in Azure Portal:
  - [ ] AAD_CLIENT_ID
  - [ ] AAD_CLIENT_SECRET
- [ ] Login flow tested with real Microsoft account
- [ ] User roles configured (if applicable)

### ✅ Data Storage Integration (Choose One)

#### Option A: Microsoft Lists
- [ ] SharePoint site accessible
- [ ] Microsoft List created with correct columns:
  - [ ] Task (Text)
  - [ ] SubTask (Text)
  - [ ] StartTime (Date & Time)
  - [ ] EndTime (Date & Time)
  - [ ] VesselName (Text)
  - [ ] ErrorDetails (Multiple lines)
  - [ ] InvestigationLink (Hyperlink)
  - [ ] Checklist (Multiple lines)
  - [ ] UserEmail (Text)
- [ ] Permissions configured
- [ ] Power Automate flow created (if needed)
- [ ] Integration tested

#### Option B: Excel Online
- [ ] Excel workbook created in OneDrive/SharePoint
- [ ] Table headers match required fields
- [ ] File permissions configured
- [ ] Microsoft Graph API permissions granted
- [ ] Integration tested

#### Option C: Azure Cosmos DB
- [ ] Cosmos DB account created
- [ ] Database created
- [ ] Container created with partition key
- [ ] Connection string saved securely
- [ ] Azure Function created for API
- [ ] CORS configured
- [ ] Integration tested

### ✅ Monitoring and Analytics (Recommended)
- [ ] Application Insights enabled
- [ ] Custom events configured
- [ ] Error tracking verified
- [ ] Performance metrics visible
- [ ] Usage analytics working
- [ ] Alerts configured for:
  - [ ] Application errors
  - [ ] High response times
  - [ ] Low availability

## Security

### ✅ Security Checklist
- [ ] HTTPS enforced (automatic with Azure Static Web Apps)
- [ ] No secrets in source code
- [ ] Environment variables used for sensitive data
- [ ] Application settings configured in Azure Portal
- [ ] CORS configured appropriately (if using APIs)
- [ ] Authentication enabled for production
- [ ] Authorization rules defined
- [ ] npm audit run (no critical vulnerabilities)
- [ ] Dependencies up to date

## Documentation

### ✅ Documentation Complete
- [ ] README.md updated with project specifics
- [ ] DEPLOYMENT.md reviewed and customized
- [ ] Team trained on how to use the application
- [ ] Admin documentation created (if needed)
- [ ] User guide created (if needed)
- [ ] Support contact information documented

## Post-Deployment

### ✅ User Acceptance Testing
- [ ] Demo conducted with stakeholders
- [ ] Feedback collected
- [ ] Issues documented
- [ ] Priority fixes implemented
- [ ] Re-tested after fixes

### ✅ Monitoring Setup
- [ ] Dashboard created for monitoring
- [ ] Error notification emails configured
- [ ] Weekly review scheduled
- [ ] Backup strategy defined
- [ ] Data retention policy documented

### ✅ Maintenance Plan
- [ ] Update schedule defined
- [ ] Backup procedures documented
- [ ] Recovery procedures tested
- [ ] Support rotation schedule created
- [ ] Escalation path defined

## Go-Live Approval

### ✅ Final Checks
- [ ] All critical issues resolved
- [ ] Performance acceptable
- [ ] Security review passed
- [ ] Stakeholder approval received
- [ ] Support team ready
- [ ] Communication plan executed
- [ ] Users notified of launch

### ✅ Launch Day
- [ ] Application accessible to all users
- [ ] Monitoring actively watched
- [ ] Support team on standby
- [ ] Success metrics being tracked
- [ ] No critical errors in first hour
- [ ] User feedback being collected

---

## Rollback Plan

If issues occur:

1. **Identify the issue:**
   - [ ] Check GitHub Actions logs
   - [ ] Check Application Insights
   - [ ] Check browser console

2. **Quick rollback:**
   ```bash
   # Revert to previous commit
   git revert HEAD
   git push origin main
   # GitHub Actions will auto-deploy previous version
   ```

3. **Or manual rollback in Azure Portal:**
   - [ ] Go to Static Web App
   - [ ] Click "Deployments"
   - [ ] Select previous successful deployment
   - [ ] Click "Redeploy"

4. **Communicate:**
   - [ ] Notify users of issue
   - [ ] Provide estimated fix time
   - [ ] Update status page (if applicable)

---

## Sign-Off

### Deployment Team

| Role | Name | Sign-Off | Date |
|------|------|----------|------|
| Developer | _____________ | ______ | ______ |
| Azure Admin | _____________ | ______ | ______ |
| Project Manager | _____________ | ______ | ______ |
| Stakeholder | _____________ | ______ | ______ |

---

## Notes

_Use this space for deployment-specific notes, issues encountered, or lessons learned:_

```
[Your notes here]
```

---

**Deployment Completed:** _______________  
**Production URL:** _______________  
**Next Review Date:** _______________

---

Print this checklist and keep it with your deployment documentation!
