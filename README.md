# Meenatchi Traders — Business Management System

A complete, production-grade ERP-style business dashboard for Meenatchi Traders.

## 📁 Folder Structure

```
meenatchi/
├── index.html              # Main entry point
├── manifest.json           # PWA manifest
├── sw.js                   # Service Worker (offline support)
├── css/
│   └── style.css           # Full dark theme styles
├── js/
│   ├── api/
│   │   └── api.js          # API layer (swap for Google Apps Script later)
│   ├── utils/
│   │   └── utils.js        # Utility functions + WA templates
│   ├── modules/
│   │   ├── dashboard.js    # Dashboard module
│   │   └── modules.js      # All other modules
│   └── app.js              # Main router + app shell
└── data/
    └── mockData.js         # Demo data (seeds localStorage on first load)
```

## 🚀 Deploy to GitHub Pages

1. Create a new GitHub repository
2. Upload all files keeping the folder structure
3. Go to **Settings → Pages → Deploy from branch → main → / (root)**
4. Your app will be live at `https://yourusername.github.io/repo-name/`

## 📱 Install as PWA

- On Android Chrome: tap **Add to Home Screen** in the browser menu
- On iOS Safari: tap **Share → Add to Home Screen**

## 🔗 Connect Google Apps Script

1. Create a Google Apps Script project connected to your Google Sheet
2. Deploy as **Web App** with "Execute as: Me" and "Who has access: Anyone"
3. Copy the Web App URL
4. Open app → **Settings → Google Sheets Integration**
5. Paste the Apps Script URL
6. Open `js/api/api.js` and set `MOCK_MODE = false`

### Apps Script skeleton (paste in your script):

```javascript
function doPost(e) {
  const data = JSON.parse(e.postData.contents);
  const ss = SpreadsheetApp.openById("YOUR_SHEET_ID");
  
  if (data.action === "save") {
    const sheet = ss.getSheetByName(data.entity) || ss.insertSheet(data.entity);
    // Find row by id and update or append
    const rows = sheet.getDataRange().getValues();
    const headers = rows[0];
    const idx = rows.slice(1).findIndex(r => r[headers.indexOf("id")] === data.record.id);
    if (idx >= 0) {
      headers.forEach((h, i) => {
        if (data.record[h] !== undefined) sheet.getRange(idx+2, i+1).setValue(data.record[h]);
      });
    } else {
      sheet.appendRow(headers.map(h => data.record[h] ?? ""));
    }
  }
  
  return ContentService.createTextOutput(JSON.stringify({success:true})).setMimeType(ContentService.MimeType.JSON);
}

function doGet(e) {
  const { action, entity } = e.parameter;
  const ss = SpreadsheetApp.openById("YOUR_SHEET_ID");
  const sheet = ss.getSheetByName(entity);
  if (!sheet) return ContentService.createTextOutput("[]").setMimeType(ContentService.MimeType.JSON);
  const [headers, ...rows] = sheet.getDataRange().getValues();
  const data = rows.map(r => Object.fromEntries(headers.map((h,i) => [h, r[i]])));
  return ContentService.createTextOutput(JSON.stringify(data)).setMimeType(ContentService.MimeType.JSON);
}
```

## 📦 Modules

| Module | Features |
|---|---|
| Dashboard | KPI cards, charts, alerts, tabs: Business/Tuition/Combined |
| Sales Entry | Multi-product orders, auto-calc, stock deduction |
| Products & Stock | Full inventory, cost calc, low-stock alerts |
| Order Tracking | Filter, mark paid, WhatsApp |
| Customer Management | CRM, loyalty points, WhatsApp |
| Tea & Coffee | Daily entry, profit calc, ledger |
| Tuition | Students, teachers, fees, class summary |
| Intelligence | Demand prediction, inventory health, insights |
| Suppliers | Supplier ledger, contact, pending |
| WhatsApp | Message builder, bulk reminders |
| Loyalty & Referrals | Points leaderboard |
| Reports | Sales, products, tuition, tea/coffee, expenses |
| Settings | Business config, GAS sync, data export/import |

## 🔧 Tech Stack

- Vanilla HTML + CSS + JavaScript (no framework needed)
- LocalStorage for offline-first data persistence
- Chart.js for analytics charts
- PWA ready (manifest + service worker)
- Google Apps Script compatible API layer
