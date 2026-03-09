# Architecture Overview - NYK Marine Task Logger

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         End Users                                │
│                (Microsoft Email Login)                           │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │ HTTPS
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Azure Static Web Apps                          │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              React Application (SPA)                      │  │
│  │  ┌────────────┐  ┌─────────────┐  ┌──────────────────┐  │  │
│  │  │   Login    │  │ Task Logger │  │  Export to CSV   │  │  │
│  │  │ Component  │  │  Component  │  │                  │  │  │
│  │  └────────────┘  └─────────────┘  └──────────────────┘  │  │
│  │                                                           │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │         Local Storage (Development)                 │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              GitHub Actions CI/CD                         │  │
│  │  (Automatic build and deploy on push)                    │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │ Authentication & Data (Production)
                         │
         ┌───────────────┼───────────────┐
         │               │               │
         ▼               ▼               ▼
┌────────────────┐ ┌──────────┐ ┌───────────────────┐
│ Microsoft      │ │Microsoft │ │ Azure Cosmos DB   │
│ Entra ID       │ │ Lists    │ │ (Optional)        │
│ (Azure AD)     │ │ (M365)   │ │                   │
│                │ │          │ │ • TaskLogger DB   │
│ • User Auth    │ │ • Task   │ │ • Logs Collection │
│ • SSO          │ │   Logs   │ │ • Partitioned by  │
│ • Roles        │ │ • Share  │ │   userId          │
│                │ │   Point  │ │                   │
└────────────────┘ └──────────┘ └───────────────────┘
```

---

## Component Architecture

### Frontend Components

```
src/app/
├── App.tsx                      # Main application container
│   ├── State: user session
│   ├── Handlers: login, logout, export
│   └── Layout: header + main content
│
├── components/
│   ├── Login.tsx                # Authentication component
│   │   ├── Email input
│   │   ├── Login validation
│   │   └── Microsoft branding
│   │
│   ├── TaskLogger.tsx           # Core task logging
│   │   ├── Task selection
│   │   ├── Dynamic form fields
│   │   ├── Time tracking
│   │   ├── Data validation
│   │   └── Recent logs display
│   │
│   └── ui/                      # Reusable UI components
│       ├── button.tsx
│       ├── input.tsx
│       ├── select.tsx
│       ├── checkbox.tsx
│       ├── card.tsx
│       └── ... (30+ components)
│
└── styles/
    ├── tailwind.css             # Tailwind imports
    ├── theme.css                # Design tokens
    └── index.css                # Global styles
```

---

## Data Flow

### Task Logging Flow

```
┌──────────────┐
│ User selects │
│    task      │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Fill required│
│    fields    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Click "Start │
│    Time"     │
└──────┬───────┘
       │
       ▼
┌──────────────┐     ┌─────────────────┐
│ Perform task │ ──▶ │ State: isRunning│
│              │     │ State: startTime│
└──────┬───────┘     └─────────────────┘
       │
       ▼
┌──────────────┐
│ Click "End   │
│    Time"     │
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────────┐
│ Create TaskLog object                │
│  • task, subTask                     │
│  • startTime, endTime                │
│  • vesselName, errorDetails          │
│  • checklist, etc.                   │
└──────┬───────────────────────────────┘
       │
       ├─────────────────────┬──────────────────┐
       │                     │                  │
       ▼                     ▼                  ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ Save to      │   │ Update UI    │   │ Send to      │
│ localStorage │   │ (Recent Logs)│   │ Backend API  │
│              │   │              │   │ (Optional)   │
└──────────────┘   └──────────────┘   └──────────────┘
```

---

## Deployment Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                    Developer Workflow                        │
└─────────────────────────────────────────────────────────────┘
         │
         │ git push
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Repository                         │
│  • Source code                                               │
│  • Configuration files                                       │
│  • GitHub Actions workflow                                   │
└─────────────────────────────────────────────────────────────┘
         │
         │ Trigger
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Actions                            │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Step 1: Checkout code                                │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Step 2: Setup Node.js 18                             │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Step 3: npm install                                  │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Step 4: npm run build                                │  │
│  │   → Vite builds to /dist                              │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Step 5: Deploy to Azure Static Web Apps              │  │
│  │   → Upload /dist contents                             │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
         │
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│             Azure Static Web Apps (Production)               │
│  • Global CDN distribution                                   │
│  • Automatic HTTPS                                           │
│  • Custom domain support                                     │
│  • Built-in authentication (optional)                        │
└─────────────────────────────────────────────────────────────┘
         │
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                       End Users                              │
└─────────────────────────────────────────────────────────────┘
```

---

## State Management

### Application State

```typescript
// App.tsx
const [user, setUser] = useState<string | null>(null);

// TaskLogger.tsx
const [isRunning, setIsRunning] = useState(false);
const [startTime, setStartTime] = useState<Date | null>(null);
const [selectedTask, setSelectedTask] = useState('');
const [selectedSubTask, setSelectedSubTask] = useState('');
const [vesselName, setVesselName] = useState('');
const [errorDetails, setErrorDetails] = useState('');
// ... more state for form fields
const [logs, setLogs] = useState<TaskLog[]>([]);
```

### Data Persistence

```
┌─────────────────────────────────────────────────────────┐
│                  Persistence Layer                       │
└─────────────────────────────────────────────────────────┘
         │
         ├───────────────┬──────────────┬─────────────────┐
         │               │              │                 │
         ▼               ▼              ▼                 ▼
┌──────────────┐  ┌───────────┐  ┌──────────┐  ┌──────────────┐
│ localStorage │  │ Microsoft │  │  Excel   │  │ Cosmos DB    │
│ (Dev only)   │  │   Lists   │  │  Online  │  │ (Enterprise) │
│              │  │ (Prod)    │  │ (Simple) │  │              │
│ • Immediate  │  │           │  │          │  │              │
│ • Browser    │  │ • Via     │  │ • Via    │  │ • Via Azure  │
│   only       │  │   Power   │  │   Graph  │  │   Functions  │
│ • No backup  │  │   Automate│  │   API    │  │              │
│              │  │ • Team    │  │ • Team   │  │ • Scalable   │
│              │  │   access  │  │   access │  │ • Real-time  │
└──────────────┘  └───────────┘  └──────────┘  └──────────────┘
```

---

## Security Architecture

### Authentication Flow (Production with Azure AD)

```
┌────────────┐
│   User     │
└─────┬──────┘
      │
      │ 1. Access app
      │
      ▼
┌────────────────────────────┐
│ Azure Static Web Apps      │
│ (Checks authentication)    │
└─────┬──────────────────────┘
      │
      │ 2. Not authenticated
      │
      ▼
┌────────────────────────────┐
│ Redirect to                │
│ /.auth/login/aad           │
└─────┬──────────────────────┘
      │
      │ 3. Azure AD login page
      │
      ▼
┌────────────────────────────┐
│ Microsoft Entra ID         │
│ (Azure AD)                 │
└─────┬──────────────────────┘
      │
      │ 4. User enters credentials
      │    and consents
      │
      ▼
┌────────────────────────────┐
│ Azure AD validates         │
│ and issues token           │
└─────┬──────────────────────┘
      │
      │ 5. Redirect with token
      │
      ▼
┌────────────────────────────┐
│ Azure Static Web Apps      │
│ (Sets auth cookie)         │
└─────┬──────────────────────┘
      │
      │ 6. Access granted
      │
      ▼
┌────────────────────────────┐
│ React Application          │
│ (User is authenticated)    │
└────────────────────────────┘
```

### Data Security

```
┌─────────────────────────────────────────────────────────┐
│                   Security Layers                        │
└─────────────────────────────────────────────────────────┘

Layer 1: Transport Security
   │
   ├─ HTTPS/TLS 1.3 (enforced)
   ├─ Azure CDN with WAF (Web Application Firewall)
   └─ DDoS protection

Layer 2: Authentication
   │
   ├─ Microsoft Entra ID (Azure AD)
   ├─ OAuth 2.0 / OpenID Connect
   └─ JWT tokens with expiration

Layer 3: Authorization
   │
   ├─ Role-based access control (RBAC)
   ├─ User-level permissions
   └─ Resource-level access control

Layer 4: Data Protection
   │
   ├─ Encryption at rest (Azure Storage)
   ├─ Encryption in transit (HTTPS)
   └─ No sensitive data in localStorage

Layer 5: Application Security
   │
   ├─ Input validation
   ├─ XSS protection
   ├─ CSRF protection
   └─ Content Security Policy (CSP)
```

---

## Performance Optimization

### Build Optimization

```
Vite Build Process
    │
    ├─ Code Splitting
    │   └─ Separate chunks for vendors, components
    │
    ├─ Tree Shaking
    │   └─ Remove unused code
    │
    ├─ Minification
    │   └─ Compress JS, CSS
    │
    ├─ Asset Optimization
    │   └─ Optimize images, fonts
    │
    └─ Output: /dist
        ├─ index.html (entry point)
        ├─ assets/
        │   ├─ index-[hash].js (main bundle ~200KB)
        │   ├─ vendor-[hash].js (dependencies ~500KB)
        │   └─ index-[hash].css (styles ~50KB)
        └─ ... (other assets)
```

### Runtime Performance

```
┌─────────────────────────────────────────────────────────┐
│              Performance Metrics                         │
└─────────────────────────────────────────────────────────┘

First Contentful Paint (FCP)
   Target: < 1.5s
   ├─ Optimized bundle size
   ├─ CDN delivery
   └─ Minimal blocking resources

Largest Contentful Paint (LCP)
   Target: < 2.5s
   ├─ Lazy loading images
   ├─ Optimized fonts
   └─ Efficient component rendering

Time to Interactive (TTI)
   Target: < 3.5s
   ├─ Code splitting
   ├─ Minimal JavaScript
   └─ Progressive enhancement

Cumulative Layout Shift (CLS)
   Target: < 0.1
   ├─ Fixed dimensions for elements
   ├─ No dynamic content injection
   └─ Skeleton loaders
```

---

## Scalability Considerations

### Horizontal Scaling

```
                    Azure Front Door
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
    Region 1          Region 2          Region 3
    (East Asia)    (Southeast Asia)   (Australia)
         │                 │                 │
    ┌────┴────┐       ┌────┴────┐       ┌────┴────┐
    │ Static  │       │ Static  │       │ Static  │
    │ Web App │       │ Web App │       │ Web App │
    └─────────┘       └─────────┘       └─────────┘
```

### Data Scaling

```
Small Scale (< 50 users)
   └─ Microsoft Lists or Excel Online
      • Up to 100,000 records
      • Regional deployment
      • Basic reporting

Medium Scale (50-500 users)
   └─ Microsoft Lists + Power BI
      • Up to 1,000,000 records
      • Power Automate for workflows
      • Advanced reporting

Large Scale (> 500 users)
   └─ Azure Cosmos DB
      • Unlimited records
      • Global distribution
      • Multi-region writes
      • Auto-scaling
      • Advanced analytics
```

---

## Monitoring and Observability

```
┌─────────────────────────────────────────────────────────┐
│                Application Insights                      │
│                                                          │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────┐ │
│  │  Performance   │  │  Availability  │  │   Usage   │ │
│  │  Metrics       │  │  Tests         │  │  Analytics│ │
│  │                │  │                │  │           │ │
│  │ • Page load    │  │ • Uptime       │  │ • Users   │ │
│  │ • API calls    │  │ • Response     │  │ • Sessions│ │
│  │ • Dependencies │  │   time         │  │ • Events  │ │
│  └────────────────┘  └────────────────┘  └───────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │              Exception Tracking                     │ │
│  │  • JavaScript errors                               │ │
│  │  • Failed API calls                                │ │
│  │  • User feedback                                   │ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │                   Alerts                           │ │
│  │  • Error rate threshold                            │ │
│  │  • Performance degradation                         │ │
│  │  • Availability issues                             │ │
│  └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## Technology Stack Details

### Frontend Framework
- **React 18.3.1**
  - Functional components
  - Hooks (useState, useEffect)
  - TypeScript for type safety

### Build Tool
- **Vite 6.3.5**
  - Fast HMR (Hot Module Replacement)
  - Optimized production builds
  - Modern ESM-based architecture

### Styling
- **Tailwind CSS 4.1.12**
  - Utility-first CSS
  - Custom theme configuration
  - JIT (Just-In-Time) compilation

### UI Components
- **Radix UI** (Headless components)
  - Accessible by default
  - Unstyled primitives
  - Full keyboard navigation

- **shadcn/ui** (Styled components)
  - Beautiful defaults
  - Fully customizable
  - Copy-paste friendly

### Icons
- **Lucide React 0.487.0**
  - Consistent icon set
  - Tree-shakable
  - TypeScript support

### Forms
- **React Hook Form 7.55.0**
  - Performance optimized
  - Minimal re-renders
  - Easy validation

### Notifications
- **Sonner 2.0.3**
  - Beautiful toast notifications
  - Accessible
  - Easy to use

---

## Browser Compatibility

```
┌─────────────────────────────────────────────────────────┐
│               Supported Browsers                         │
└─────────────────────────────────────────────────────────┘

Desktop:
  ✓ Chrome 90+
  ✓ Firefox 88+
  ✓ Safari 14+
  ✓ Edge 90+

Mobile:
  ✓ Chrome Android (latest)
  ✓ Safari iOS 14+
  ✓ Samsung Internet 14+

Not Supported:
  ✗ Internet Explorer 11
  ✗ Opera Mini
  ✗ UC Browser
```

---

## API Integration Points (Future)

```
┌─────────────────────────────────────────────────────────┐
│              External Integrations                       │
└─────────────────────────────────────────────────────────┘

Current:
  • None (standalone application)

Planned:
  ├─ Microsoft Graph API
  │  └─ User profile, email, calendar
  │
  ├─ SharePoint REST API
  │  └─ Lists, documents, permissions
  │
  ├─ Power Automate
  │  └─ Workflows, approvals, notifications
  │
  ├─ Azure Cosmos DB REST API
  │  └─ Data persistence, queries
  │
  └─ Power BI Embedded
     └─ Reports, dashboards, analytics
```

---

## Disaster Recovery

```
┌─────────────────────────────────────────────────────────┐
│           Backup and Recovery Strategy                   │
└─────────────────────────────────────────────────────────┘

Application Code:
  ├─ Source: GitHub (primary)
  ├─ Backup: Git mirrors
  └─ Recovery: Redeploy from GitHub

Static Assets:
  ├─ Source: Azure Static Web Apps
  ├─ Backup: Azure Storage (geo-redundant)
  └─ Recovery: Automatic (Azure handles)

Data:
  ├─ Microsoft Lists: SharePoint backup
  ├─ Excel Online: OneDrive backup
  ├─ Cosmos DB: Automatic backups (every 4 hours)
  └─ Recovery Time Objective (RTO): < 1 hour

Recovery Point Objective (RPO):
  ├─ Code: 0 (version controlled)
  ├─ Configuration: 0 (infrastructure as code)
  └─ Data: < 4 hours (Cosmos DB backups)
```

---

This architecture is designed to be:
- **Scalable**: From 10 to 10,000 users
- **Secure**: Multiple layers of security
- **Performant**: Fast load times globally
- **Maintainable**: Clean code, good documentation
- **Cost-effective**: Start free, scale as needed

For implementation details, see:
- [DEPLOYMENT.md](./DEPLOYMENT.md) - Step-by-step deployment guide
- [DATA_STORAGE_GUIDE.md](./DATA_STORAGE_GUIDE.md) - Storage options
- [README.md](./README.md) - Project overview
