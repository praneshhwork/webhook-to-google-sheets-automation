# 🚀 Webhook to Google Sheets Automation with n8n

An automated data collection workflow built using **n8n, Webhooks, and Google Sheets**. This project receives data from external applications through a webhook and automatically stores the submitted information in Google Sheets.

## 📌 Project Overview

Manually collecting and entering data into spreadsheets can be time-consuming.

This project automates the process by using an n8n Webhook Trigger to receive incoming data from a form, application, or HTTP request and automatically append it to a Google Sheets spreadsheet.

Whenever a new submission is received, the workflow processes the data and stores it in Google Sheets without manual intervention.

## ✨ Features

- 🔗 **Webhook Integration** – Receives data from external applications.
- 📥 **Automatic Data Collection** – Captures incoming form submissions.
- 📊 **Google Sheets Integration** – Stores submitted information automatically.
- ⚡ **Real-Time Automation** – Processes data whenever a webhook request arrives.
- 🔄 **Data Mapping** – Maps incoming JSON fields to spreadsheet columns.
- 🛠️ **No Manual Entry** – Eliminates repetitive data entry tasks.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Webhook | Receive incoming data |
| Google Sheets | Store collected data |
| HTTP Request | Send test webhook requests |
| JSON | Data exchange format |
| Docker | Local n8n hosting (optional) |

## 🔄 Workflow Architecture

The workflow follows these steps:

1. **Webhook Trigger** – Receives incoming data through a webhook URL.
2. **Data Processing** – Extracts the submitted information from the request.
3. **Google Sheets** – Connects to the selected spreadsheet.
4. **Append Row** – Automatically inserts the incoming data into a new spreadsheet row.
5. **Response** – Sends a response confirming successful webhook processing.

## 📋 Example Input Data

The webhook accepts JSON data such as:

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "phone": "+919876543210",
  "company": "ABC Technologies",
  "message": "Interested in your services"
}
```

## 📊 Google Sheets Output

The submitted information is automatically stored in Google Sheets.

| Name | Email | Phone | Company | Message |
|---|---|---|---|---|
| John Smith | john@example.com | +919876543210 | ABC Technologies | Interested in your services |

## ⚙️ Requirements

Before running this project, make sure you have:

- An n8n instance (self-hosted or cloud).
- A Google account.
- A Google Sheets spreadsheet.
- Google Sheets credentials configured in n8n.
- Basic knowledge of webhook requests and JSON.

## 🚀 Installation & Setup

### Step 1: Create an n8n Workflow

1. Open your n8n instance.
2. Create a new workflow.
3. Add a **Webhook Trigger** node.
4. Set the HTTP Method to `POST`.
5. Configure a webhook path, for example:

```text
webhook-to-google-sheets
```

### Step 2: Configure Google Sheets

1. Create a new Google Spreadsheet.
2. Add column headers such as Name, Email, Phone, Company, and Message.
3. Add a Google Sheets node to your n8n workflow.
4. Connect your Google account.
5. Select your spreadsheet and worksheet.
6. Choose the **Append Row** operation.
7. Map the incoming webhook fields to the corresponding spreadsheet columns.

### Step 3: Test the Webhook

Send a POST request to your n8n webhook URL.

Example using PowerShell:

```powershell
$body = @{
    name = "John Smith"
    email = "john@example.com"
    phone = "+919876543210"
    company = "ABC Technologies"
    message = "Interested in your services"
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:5678/webhook-test/webhook-to-google-sheets" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

### Step 4: Activate the Workflow

Once testing is successful:

1. Save the workflow.
2. Activate the workflow.
3. Use the Production Webhook URL for real submissions.

New webhook submissions will automatically be added to Google Sheets.

## 📂 Project Structure

```text
Webhook-to-Google-Sheets/
│
├── README.md
├── webhook-google-sheets.json
└── screenshots/
    └── workflow.png
```

## 🎯 Use Cases

This automation can be used for:

- Customer registration forms.
- Website contact forms.
- Business lead collection.
- Job application submissions.
- Customer feedback collection.
- Event registration systems.
- Real estate inquiry forms.

## 📈 Future Improvements

- Add email notifications for new submissions.
- Integrate Slack or Telegram alerts.
- Validate incoming email addresses and phone numbers.
- Prevent duplicate submissions.
- Add AI-powered lead qualification.
- Automatically categorize incoming leads.
- Connect website forms directly to the webhook.

## 👨‍💻 Author

Created as a hands-on **n8n Workflow Automation Project**.

## ⭐ Support

If you find this project useful, consider giving this repository a ⭐ on GitHub!

---

**Built with ❤️ using n8n, Webhooks, and Google Sheets.**
