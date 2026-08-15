# 📩 Website Contact Form Lead Automation with n8n

An automated lead management workflow built with **n8n** that processes website contact form submissions.

Whenever a visitor submits the contact form, the workflow automatically:

1. Receives the form data through a Webhook
2. Saves the lead into Google Sheets
3. Sends a confirmation email to the client
4. Sends a new lead notification email to the admin
5. Returns a response to the website

---

## 🚀 Workflow

Website Contact Form
        ↓
     Webhook
        ↓
   Google Sheets
        ↓
   ┌────┴─────┐
   ↓          ↓
Email Client  Email Admin
        ↓
Respond to Webhook

---

## ✨ Features

- 📩 Receive website contact form submissions
- 🔗 Webhook-based automation
- 📊 Automatically store leads in Google Sheets
- 📧 Send confirmation email to the client
- 🔔 Notify admin about new leads
- ⚡ Fully automated lead processing
- 🔄 Return response to the website

---

## 🛠️ Technologies Used

- **n8n** – Workflow automation
- **Webhook** – Receive website form data
- **Google Sheets** – Lead storage
- **Gmail** – Email notifications
- **HTTP/Webhook Response** – Return status to website

---
