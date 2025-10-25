# 🏠 Housing Monitor Bot

Automated real-time housing listing monitor with Telegram notifications using n8n workflow automation.

## ✨ Features

- 🔍 Automatic API monitoring (configurable interval)
- 🏘️ Customizable street and city filters
- 🔔 Instant Telegram notifications
- 👥 Multi-subscriber support
- 📊 Duplicate prevention (same listing won't be notified twice)
- ⚙️ Easy subscribe/unsubscribe management via Telegram commands
- 💾 Persistent storage with n8n Data Tables

## 📋 Requirements

- [n8n](https://n8n.io/) (self-hosted or cloud)
- Telegram Bot (via [@BotFather](https://t.me/botfather))
- Housing API endpoint (JSON format)

## 🚀 Quick Start

### 1. Create Telegram Bot

1. Message [@BotFather](https://t.me/botfather) on Telegram
2. Send `/newbot` and follow instructions
3. Save your bot token

### 2. Setup n8n Data Tables

Create two data tables in your n8n instance:

**Table 1: `telegram_subscribers`**
```
- chatId (number)
- status (string)
```

**Table 2: `notified_listings`**
```
- listingId (number)
- notifiedAt (dateTime)
```

### 3. Import Workflow

1. Download `housing-monitor-bot.json`
2. In n8n, click **Import from File**
3. Select the JSON file

### 4. Configure Workflow

Replace these placeholders:

#### In "Search Listings" node:
```javascript
const SEARCH_STREET = 'your-street-name'.toLowerCase();
const SEARCH_CITY = 'your-city-name'.toLowerCase();
```

#### In "Fetch API" node:
```
URL: https://YOUR-API-ENDPOINT.com/api/v1/listings
```

#### In all Telegram nodes:
- Add your Telegram Bot credentials
- Replace `YOUR_TELEGRAM_CREDENTIAL_ID`

#### In all Data Table nodes:
- Select your created data tables
- Replace `YOUR_SUBSCRIBERS_TABLE_ID`
- Replace `YOUR_NOTIFIED_LISTINGS_TABLE_ID`

### 5. Activate Workflow

1. Save the workflow
2. Toggle **Active** switch
3. Done! 🎉

## 💬 Telegram Commands

Users can interact with your bot using these commands:

- `/subscribe` or `/start` - Subscribe to listing alerts
- `/unsubscribe` or `/stop` - Unsubscribe from alerts
- `/status` - Check subscription status

## 🏗️ Architecture
```
┌─────────────────┐
│  Every 5 Sec    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Fetch API     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Search Listings │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│     Found?      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Get Notified   │
│   List (DB)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Check If New   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Is New?      │
└────┬────────────┘
     │ (Yes)
     ▼
┌─────────────────┐
│  Insert to DB   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Get Subscribers │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Send Telegram   │
└─────────────────┘
```

## 📊 Database Schema

### telegram_subscribers
| Column  | Type   | Description                    |
|---------|--------|--------------------------------|
| chatId  | number | Telegram chat ID               |
| status  | string | "subscribe" or "unsubscribe"   |

### notified_listings
| Column     | Type     | Description                  |
|------------|----------|------------------------------|
| listingId  | number   | Unique listing identifier    |
| notifiedAt | dateTime | When notification was sent   |

## ⚙️ Configuration

### Change Check Interval

In "Every 5 Seconds" node, modify:
```
secondsInterval: 5  // Change to desired seconds
```

### Customize Notification Message

In "Send to Subscribers" node, edit the text template to match your needs.

### API Response Format

The workflow expects this JSON structure:
```json
{
  "data": [
    {
      "ID": 12345,
      "street": "Example Street",
      "gemeenteGeoLocatieNaam": "City Name",
      "houseNumber": "42",
      "houseNumberAddition": "A",
      "publicationDate": "2025-01-01T10:00:00Z",
      "closingDate": "2025-02-01T17:00:00Z",
      "availableFromDate": "2025-03-01T00:00:00Z",
      "totalRent": 1250.50,
      "urlKey": "12345-example-street-42-city"
    }
  ]
}
```

## 🐛 Troubleshooting

### Bot doesn't respond to commands
- Check Telegram credentials are correctly configured
- Verify webhook is active in Telegram node settings

### Duplicate notifications
- Ensure "Insert_NewId_to_DB" node is connected
- Check `notified_listings` table is populated

### No notifications received
- Verify you're subscribed: send `/status` to bot
- Check execution logs in n8n
- Confirm API returns matching listings

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

MIT License - see LICENSE file for details

## 🙏 Acknowledgments

- [n8n.io](https://n8n.io/) - Workflow automation platform
- Telegram Bot API

## 📧 Support

For issues or questions, please open an issue on GitHub.

---

Made with n8n
```

---

## 📁 File structure:
```
housing-monitor-bot/
│
├── README.md
├── LICENSE (MIT)
├── .gitignore
│
├── workflow/
│   └── housing-monitor-bot.json
│
├── docs/
│   ├── SETUP.md
│   ├── API-FORMAT.md
│   └── screenshots/
│       ├── workflow-overview.png
│       ├── telegram-commands.png
│       └── notification-example.png
│
└── examples/
    ├── api-response-example.json
    └── custom-message-template.txt
