# Data Storage Options for NYK Marine Task Logger

This guide helps you choose and implement the best data storage solution for your task logging needs.

## 📊 Comparison Table

| Feature | Microsoft Lists | Excel Online | Azure Cosmos DB |
|---------|----------------|--------------|-----------------|
| **Setup Time** | 15 minutes | 10 minutes | 30-60 minutes |
| **Cost** | Included in M365 | Included in M365 | Pay-per-use (~$25/month) |
| **Best For** | Teams using SharePoint | Small teams, simple needs | Enterprise, high volume |
| **Scalability** | Up to 30M items | Limited (~1M rows) | Virtually unlimited |
| **Integration** | Native M365 | Native M365 | Requires development |
| **Real-time Sync** | Via Power Automate | Via Graph API | Built-in |
| **Reporting** | Power BI, Excel | Excel, Power BI | Power BI, custom dashboards |
| **Backup** | Automatic (M365) | Automatic (OneDrive) | Configure manually |
| **Offline Support** | Limited | Limited | Yes (with sync) |
| **Mobile Access** | SharePoint app | Excel mobile | Custom app needed |

---

## Option 1: Microsoft Lists (Recommended)

**Best for:** Teams already using Microsoft 365 and SharePoint

### Pros
✅ No additional cost (included in M365)  
✅ Easy to set up and use  
✅ Built-in permissions and sharing  
✅ Power Automate integration  
✅ Native mobile app  
✅ Familiar interface for users  

### Cons
❌ Limited to 30 million items per list  
❌ Requires SharePoint access  
❌ Some learning curve for advanced features  

### Setup Instructions

#### Step 1: Create the List

1. **Go to SharePoint:**
   - Navigate to your SharePoint site
   - Click **"New"** → **"List"**
   - Name: `NYK Marine Task Logs`
   - Click **"Create"**

2. **Add Columns:**

| Column Name | Type | Required | Settings |
|-------------|------|----------|----------|
| Task | Single line of text | Yes | - |
| SubTask | Single line of text | No | - |
| StartTime | Date and time | Yes | Include time |
| EndTime | Date and time | Yes | Include time |
| Duration | Number | No | Decimal, 2 places |
| VesselName | Single line of text | No | - |
| Subject | Single line of text | No | - |
| ErrorDetails | Multiple lines of text | No | Plain text |
| InvestigationLink | Hyperlink | No | - |
| ChecklistItems | Multiple lines of text | No | Plain text |
| FixFlag | Choice | No | Choices: FIXED, UNFIX |
| UnfixKey | Single line of text | No | - |
| AblogId | Single line of text | No | - |
| ErrorCount | Number | No | No decimals |
| UserEmail | Single line of text | Yes | - |
| CreatedBy | Person | No | Auto-filled |

3. **Configure Permissions:**
   - Click ⚙️ (Settings) → **"List settings"**
   - Click **"Permissions for this list"**
   - Set appropriate access levels for your team

#### Step 2: Create Power Automate Flow

1. **Create Flow:**
   - In your list, click **"Integrate"** → **"Power Automate"** → **"Create a flow"**
   - Choose **"When an HTTP request is received"** template

2. **Configure Trigger:**
   ```json
   {
     "type": "object",
     "properties": {
       "task": { "type": "string" },
       "subTask": { "type": "string" },
       "startTime": { "type": "string" },
       "endTime": { "type": "string" },
       "vesselName": { "type": "string" },
       "errorDetails": { "type": "string" },
       "investigationLink": { "type": "string" },
       "checklist": { "type": "array" },
       "userEmail": { "type": "string" }
     }
   }
   ```

3. **Add Action:**
   - Click **"New step"**
   - Search for **"Create item"** (SharePoint)
   - Select your list
   - Map fields from HTTP request to list columns

4. **Save and Test:**
   - Save the flow
   - Copy the **HTTP POST URL**
   - Use this URL in your application

#### Step 3: Integrate with Application

Add this function to your TaskLogger component:

```typescript
const saveToSharePoint = async (log: TaskLog) => {
  const flowUrl = 'YOUR_FLOW_HTTP_POST_URL';
  
  try {
    const response = await fetch(flowUrl, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        task: log.task,
        subTask: log.subTask,
        startTime: log.startTime.toISOString(),
        endTime: log.endTime?.toISOString(),
        vesselName: log.vesselName,
        errorDetails: log.errorDetails,
        investigationLink: log.investigationLink,
        checklist: log.checklist,
        userEmail: user
      })
    });
    
    if (response.ok) {
      toast.success('Saved to SharePoint');
    }
  } catch (error) {
    console.error('Error saving to SharePoint:', error);
    toast.error('Failed to save to SharePoint');
  }
};
```

---

## Option 2: Excel Online

**Best for:** Small teams needing simple spreadsheet-based tracking

### Pros
✅ Familiar Excel interface  
✅ Easy data analysis  
✅ No additional cost  
✅ Quick setup  
✅ Direct editing possible  

### Cons
❌ Limited scalability  
❌ No automatic validation  
❌ Concurrent editing challenges  
❌ Limited API capabilities  

### Setup Instructions

#### Step 1: Create Excel Workbook

1. **Go to OneDrive or SharePoint:**
   - Click **"New"** → **"Excel workbook"**
   - Name: `NYK_Marine_Task_Logs.xlsx`

2. **Create Table:**
   - Add headers in Row 1:
     - A: Task
     - B: SubTask
     - C: Start Time
     - D: End Time
     - E: Duration (mins)
     - F: Vessel Name
     - G: Subject
     - H: Error Details
     - I: Investigation Link
     - J: Checklist Items
     - K: Fix Flag
     - L: Unfix Key
     - M: Ablog ID
     - N: Error Count
     - O: User Email

3. **Format as Table:**
   - Select all headers
   - Click **"Format as Table"**
   - Choose a style
   - Check **"My table has headers"**
   - Name the table: `TaskLogs`

4. **Share the File:**
   - Click **"Share"**
   - Set appropriate permissions for your team

#### Step 2: Get Microsoft Graph API Access

1. **Register App in Azure AD:**
   - Go to [portal.azure.com](https://portal.azure.com)
   - Navigate to **Azure Active Directory** → **App registrations**
   - Click **"New registration"**
   - Name: `Task Logger Excel Integration`
   - Click **"Register"**

2. **Configure API Permissions:**
   - Click **"API permissions"**
   - Add permissions:
     - `Files.ReadWrite.All`
     - `User.Read`
   - Click **"Grant admin consent"**

3. **Create Client Secret:**
   - Click **"Certificates & secrets"**
   - Create new client secret
   - Save the value securely

#### Step 3: Integrate with Application

```typescript
// Install Microsoft Graph SDK
// npm install @microsoft/microsoft-graph-client

import { Client } from '@microsoft/microsoft-graph-client';

const saveToExcel = async (log: TaskLog) => {
  const client = Client.init({
    authProvider: (done) => {
      done(null, accessToken); // Get from your auth flow
    }
  });

  const values = [[
    log.task,
    log.subTask || '',
    log.startTime.toLocaleString(),
    log.endTime?.toLocaleString() || '',
    ((log.endTime!.getTime() - log.startTime.getTime()) / 60000).toFixed(1),
    log.vesselName || '',
    log.subject || '',
    log.errorDetails || '',
    log.investigationLink || '',
    log.checklist?.join('; ') || '',
    log.fixFlag || '',
    log.unfixKey || '',
    log.ablogId || '',
    log.errorCount || '',
    user
  ]];

  try {
    await client
      .api('/me/drive/items/{FILE_ID}/workbook/tables/TaskLogs/rows')
      .post({ values });
    
    toast.success('Saved to Excel');
  } catch (error) {
    console.error('Error saving to Excel:', error);
    toast.error('Failed to save to Excel');
  }
};
```

---

## Option 3: Azure Cosmos DB

**Best for:** Enterprise deployments with high volume and scalability needs

### Pros
✅ Unlimited scalability  
✅ Global distribution  
✅ Low latency (<10ms)  
✅ Automatic indexing  
✅ Rich querying  
✅ Real-time sync  

### Cons
❌ Requires development work  
❌ Additional cost  
❌ Steeper learning curve  
❌ Needs Azure Functions for API  

### Setup Instructions

#### Step 1: Create Cosmos DB Account

```bash
# Using Azure CLI
az cosmosdb create \
  --name nyk-marine-db \
  --resource-group rg-nyk-marine \
  --default-consistency-level Session \
  --locations regionName=EastAsia failoverPriority=0
```

Or via Azure Portal:
1. Search for **"Azure Cosmos DB"**
2. Click **"Create"**
3. API: **"Core (SQL)"**
4. Account name: `nyk-marine-db`
5. Location: Choose closest region
6. Click **"Review + create"**

#### Step 2: Create Database and Container

```bash
# Create database
az cosmosdb sql database create \
  --account-name nyk-marine-db \
  --resource-group rg-nyk-marine \
  --name TaskLogger

# Create container
az cosmosdb sql container create \
  --account-name nyk-marine-db \
  --database-name TaskLogger \
  --name Logs \
  --partition-key-path "/userId" \
  --throughput 400
```

#### Step 3: Create Azure Function for API

1. **Create Function App:**
```bash
az functionapp create \
  --resource-group rg-nyk-marine \
  --consumption-plan-location eastasia \
  --runtime node \
  --runtime-version 18 \
  --functions-version 4 \
  --name nyk-task-logger-api
```

2. **Create Function (POST /api/logs):**

```javascript
// function.json
{
  "bindings": [
    {
      "type": "httpTrigger",
      "direction": "in",
      "name": "req",
      "methods": ["post"],
      "route": "logs"
    },
    {
      "type": "cosmosDB",
      "direction": "out",
      "name": "outputDocument",
      "databaseName": "TaskLogger",
      "collectionName": "Logs",
      "createIfNotExists": false,
      "connectionStringSetting": "CosmosDbConnectionString",
      "partitionKey": "{userId}"
    },
    {
      "type": "http",
      "direction": "out",
      "name": "res"
    }
  ]
}

// index.js
module.exports = async function (context, req) {
  const log = req.body;
  
  context.bindings.outputDocument = {
    id: `${log.userId}-${Date.now()}`,
    ...log,
    timestamp: new Date().toISOString()
  };

  context.res = {
    status: 201,
    body: { message: "Log saved successfully" }
  };
};
```

#### Step 4: Configure CORS

```bash
az functionapp cors add \
  --name nyk-task-logger-api \
  --resource-group rg-nyk-marine \
  --allowed-origins https://your-app.azurestaticapps.net
```

#### Step 5: Integrate with Application

```typescript
const saveToCosmos = async (log: TaskLog) => {
  const apiUrl = 'https://nyk-task-logger-api.azurewebsites.net/api/logs';
  
  try {
    const response = await fetch(apiUrl, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-functions-key': 'YOUR_FUNCTION_KEY' // Get from Azure Portal
      },
      body: JSON.stringify({
        userId: user,
        task: log.task,
        subTask: log.subTask,
        startTime: log.startTime.toISOString(),
        endTime: log.endTime?.toISOString(),
        duration: (log.endTime!.getTime() - log.startTime.getTime()) / 60000,
        vesselName: log.vesselName,
        errorDetails: log.errorDetails,
        investigationLink: log.investigationLink,
        checklist: log.checklist
      })
    });
    
    if (response.ok) {
      toast.success('Saved to database');
    }
  } catch (error) {
    console.error('Error saving to Cosmos DB:', error);
    toast.error('Failed to save to database');
  }
};
```

---

## Cost Comparison (Monthly Estimates)

### Microsoft Lists
- **Cost:** $0 (included in Microsoft 365)
- **Assumptions:** Using existing M365 subscription

### Excel Online
- **Cost:** $0 (included in Microsoft 365)
- **Assumptions:** Using existing M365 subscription

### Azure Cosmos DB
- **Database:** $24/month (400 RU/s provisioned)
- **Storage:** $0.25/GB (~$2.50 for 10GB)
- **Function App:** $0 (consumption plan, first 1M free)
- **Total:** ~$26-30/month

---

## Migration Path

Start simple, scale as needed:

```
Phase 1: localStorage (Development)
    ↓
Phase 2: Excel Online (Small team testing)
    ↓
Phase 3: Microsoft Lists (Production rollout)
    ↓
Phase 4: Cosmos DB (Enterprise scale)
```

---

## Decision Matrix

Choose based on your needs:

| Your Situation | Recommended Solution |
|----------------|---------------------|
| < 10 users, testing | Excel Online |
| < 50 users, SharePoint available | Microsoft Lists |
| > 50 users, need advanced features | Microsoft Lists + Power BI |
| > 200 users, global teams | Cosmos DB |
| High transaction volume (>10k/day) | Cosmos DB |
| Need offline support | Cosmos DB with sync |
| Limited budget | Excel or Lists |
| Need custom reporting | Any + Power BI |

---

## Support Resources

### Microsoft Lists
- [Documentation](https://support.microsoft.com/lists)
- [Power Automate](https://flow.microsoft.com)

### Excel Online
- [Microsoft Graph API](https://learn.microsoft.com/graph/api/resources/excel)
- [Excel JavaScript API](https://learn.microsoft.com/office/dev/add-ins/reference/overview/excel-add-ins-reference-overview)

### Azure Cosmos DB
- [Documentation](https://learn.microsoft.com/azure/cosmos-db/)
- [Pricing Calculator](https://cosmos.azure.com/capacitycalculator/)
- [Best Practices](https://learn.microsoft.com/azure/cosmos-db/sql/best-practice-dotnet)

---

## Questions?

Refer to the main [DEPLOYMENT.md](./DEPLOYMENT.md) guide for general deployment instructions.

**Need help choosing?** Consider:
1. Team size
2. Existing Microsoft 365 setup
3. Budget constraints
4. Technical expertise available
5. Expected growth over next 12 months

Most teams should start with **Microsoft Lists** and migrate to Cosmos DB only if needed.
