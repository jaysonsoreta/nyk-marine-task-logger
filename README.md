# NYK Marine Task Logger

A comprehensive task logging application for NYK Marine operations, built with React, TypeScript, and Tailwind CSS. Designed for deployment on Azure Static Web Apps.

## Features

### 🔐 Authentication
- Microsoft email login (ready for Azure AD integration)
- Secure user session management

### 📝 Task Logging
- **Multiple Task Categories:**
  - Cleansing (Error Investigation, Email, Team Chat, ROSE Monitor, MRV Indexing)
  - No Transaction
  - Training/Coaching/Meeting
  - Break (various durations)
  - Bio Break
  - Personal Transaction

### 📊 Cleansing Tasks Include:
- Vessel name tracking (auto-uppercase)
- Error details documentation
- Investigation link storage
- Comprehensive SOP checklist
- ROSE Monitor missing report tracking
- MRV error list indexing with count

### ⏱️ Time Tracking
- Start/End time logging
- Automatic duration calculation
- Real-time task status

### 📤 Data Export
- Export logs to CSV format
- Download logs for reporting
- Local storage persistence

### 📱 Responsive Design
- Works on desktop, tablet, and mobile
- Modern, clean interface
- Intuitive user experience

## Technology Stack

- **Frontend:** React 18 + TypeScript
- **Styling:** Tailwind CSS v4
- **UI Components:** Radix UI + shadcn/ui
- **Icons:** Lucide React
- **Notifications:** Sonner
- **Build Tool:** Vite
- **Deployment:** Azure Static Web Apps

## Getting Started

### Prerequisites
- Node.js 18 or later
- npm or pnpm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR-USERNAME/nyk-marine-task-logger.git
cd nyk-marine-task-logger
```

2. Install dependencies:
```bash
npm install
```

3. Run development server:
```bash
npm run dev
```

4. Open your browser at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The production-ready files will be in the `dist` folder.

## Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for comprehensive deployment instructions including:

- Azure Static Web Apps deployment
- Microsoft authentication setup
- Data storage options (Microsoft Lists, Excel, Cosmos DB)
- Custom domain configuration
- Monitoring and maintenance

## Project Structure

```
nyk-marine-task-logger/
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── ui/              # Reusable UI components
│   │   │   ├── Login.tsx        # Login component
│   │   │   └── TaskLogger.tsx   # Main task logger component
│   │   └── App.tsx              # Main application
│   ├── styles/
│   │   ├── index.css
│   │   ├── tailwind.css
│   │   └── theme.css
├── .github/
│   └── workflows/
│       └── azure-static-web-apps.yml  # CI/CD workflow
├── staticwebapp.config.json     # Azure configuration
├── package.json
├── vite.config.ts
├── DEPLOYMENT.md                # Deployment guide
└── README.md
```

## Usage

### Logging a Task

1. **Login** with your Microsoft email
2. **Select a task** from the dropdown menu
3. **Choose a sub-task** (if applicable)
4. **Fill in required fields** based on the task type:
   - For Cleansing tasks: Vessel name, error details, investigation link, checklist
   - For MRV Indexing: Vessel name and error count
5. **Click "Start Time"** to begin logging
6. **Click "End Time"** when task is complete
7. Task is automatically saved to local storage

### Exporting Logs

1. Click the **"Export Logs"** button in the header
2. A CSV file will be downloaded with all your logged tasks
3. Open in Excel or any spreadsheet application for analysis

## Data Storage Recommendations

For production use, consider integrating with:

### Microsoft Lists (Recommended)
- Native Microsoft 365 integration
- Easy to set up and manage
- Built-in permissions and sharing
- Good for teams already using SharePoint

### Excel Online
- Simple and familiar interface
- Good for small teams
- Easy reporting and analysis
- Limited scalability

### Azure Cosmos DB
- Enterprise-grade scalability
- Global distribution
- Low latency
- Best for large-scale operations

See [DEPLOYMENT.md](./DEPLOYMENT.md) for setup instructions.

## Security Considerations

- All data currently stored in browser localStorage (development only)
- For production, implement server-side storage
- Use Azure AD for authentication
- Never store sensitive data in localStorage
- Implement proper access controls
- Regular security audits recommended

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is proprietary and confidential. Unauthorized copying or distribution is prohibited.

## Support

For issues or questions:
- Create an issue in this repository
- Contact your system administrator
- Refer to [DEPLOYMENT.md](./DEPLOYMENT.md) for deployment help

## Roadmap

- [ ] Azure AD authentication integration
- [ ] Microsoft Lists/SharePoint integration
- [ ] Real-time sync across devices
- [ ] Advanced reporting dashboard
- [ ] Mobile app (React Native)
- [ ] Offline mode support
- [ ] Multi-language support
- [ ] Role-based access control
- [ ] Audit trail and history

## Acknowledgments

- Built with [Vite](https://vitejs.dev/)
- UI components from [shadcn/ui](https://ui.shadcn.com/)
- Icons from [Lucide](https://lucide.dev/)
- Deployed on [Azure Static Web Apps](https://azure.microsoft.com/services/app-service/static/)

---

**NYK Marine Task Logger** - Streamlining marine task management and reporting.
