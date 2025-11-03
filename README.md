# 🧳 alx_travel_app_0x03

## Milestone 5: Setting Up Background Jobs for Email Notifications

This project enhances the **alx_travel_app** by introducing **asynchronous background processing** using **Celery** and **RabbitMQ**.  
The main goal is to send booking confirmation emails in the background without blocking the main user request — improving performance and user experience.

---

## 🚀 Overview

In many travel and booking systems, sending emails immediately after a booking is important but can delay user responses.  
This milestone implements **Celery** with **RabbitMQ** as a **message broker**, allowing email notifications to be sent asynchronously after a booking is made.

---

## 🧠 Learning Objectives

By completing this milestone, you will:

- Integrate **Celery** with **RabbitMQ** in a Django project.  
- Configure **asynchronous task processing** for better performance.  
- Implement **email notifications** triggered by user actions.  
- Use **Django’s email backend** to send automated messages.  

---

## ✅ Learning Outcomes

After completion, you should be able to:

- Configure and run Celery with RabbitMQ.  
- Define and manage **shared Celery tasks**.  
- Trigger tasks from Django views using `.delay()`.  
- Test asynchronous task execution (e.g., sending emails).  

---

## 🧩 Technologies Used

| Tool / Library | Purpose |
|-----------------|----------|
| **Django** | Backend framework |
| **Celery** | Task queue for background processing |
| **RabbitMQ** | Message broker for Celery |
| **SMTP / Gmail** | Email backend for sending notifications |

---

## ⚙️ Setup Instructions

### 1. Clone or Duplicate Project
```bash
cd alx_travel_app_0x03

