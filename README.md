# Smart College Admission System using n8n

An automated college admission workflow built using n8n, Docker, Google Sheets API, and Gmail OAuth integration.

This project automates the student admission process including eligibility evaluation, scholarship processing, cloud data storage, and automated email notifications.

---

# Features

- Student Admission Form
- Eligibility Check Automation
- Scholarship Eligibility Processing
- Google Sheets Integration
- Student Confirmation Email
- Admin Notification Email
- Dynamic Application ID Generation
- Docker-based Local Deployment
- OAuth 2.0 Authentication

---

# Workflow

Form Submission  
→ Generate Application ID  
→ Check Eligibility  
→ Check Scholarship Eligibility  
→ Store Data in Google Sheets  
→ Send Student Confirmation Email  
→ Send Admin Notification Email  

---

# Eligibility Criteria

| Condition | Result |
|-----------|--------|
| Percentage >= 75 | Eligible |
| Percentage < 75 | Not Eligible |
| Percentage > 90 | Scholarship Eligible |

---

# Technologies Used

- n8n
- Docker
- Google Sheets API
- Gmail API
- OAuth 2.0
- ngrok (for public access)

---

# Form Fields

- Name
- Email
- Percentage
- Course

---

# Google Sheets Data Storage

The following data is stored automatically:

- Application ID
- Student Name
- Email
- Percentage
- Course
- Eligibility Status
- Scholarship Status

---

# Email Automation

## Student Email

Automatically sends:
- Admission Confirmation
- Eligibility Status
- Scholarship Status

## Admin Email

Automatically notifies admin when a new application is submitted.

---

# Docker Setup

Run n8n locally using Docker:

# Project Structure
Form Trigger
   ↓
Edit Fields
   ↓
IF Eligibility Check
   ↓
IF Scholarship Check
   ↓
Google Sheets
   ├── Student Email
   └── Admin Email

```bash
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n

