# Scheduled_Mass_Emailing_System_Using_AWS
# 🚀 Scheduled Mass Emailing System using AWS

A serverless email automation system built using AWS services like **S3, Lambda, SES, EventBridge, IAM, and CloudWatch**.

## 📌 Features
- Automated scheduled email sending
- Bulk email processing
- Serverless architecture
- CSV-based recipient management
- CloudWatch logging & monitoring
- Secure IAM permissions

---

## 🏗️ Architecture

```bash
EventBridge
    ↓
AWS Lambda
    ↓
Read CSV from S3
    ↓
Send Emails using SES
    ↓
CloudWatch Logs
```

---

## 🛠️ AWS Services Used

- Amazon S3
- AWS Lambda
- Amazon SES
- Amazon EventBridge
- IAM
- Amazon CloudWatch

---

## 📂 Project Workflow

1. EventBridge triggers Lambda on schedule
2. Lambda reads `emails.csv` from S3
3. CSV data is parsed
4. SES sends emails to recipients
5. CloudWatch stores logs

---

## 💻 Tech Stack

- Node.js
- AWS SDK
- Amazon S3
- AWS Lambda
- Amazon SES
- EventBridge

---

## 📄 Sample CSV

```csv
email,name
john@example.com,John
alice@example.com,Alice
```

---

## 🚀 Future Improvements

- HTML Email Templates
- DynamoDB Integration
- Retry Mechanism
- SQS Queue Support
- Unsubscribe Feature

---

## 👨‍💻 Author

**Vairavel A**
