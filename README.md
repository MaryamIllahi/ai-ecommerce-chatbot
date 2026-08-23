# 🤖 AI-Powered E-Commerce Chatbot

An AI-powered E-Commerce website integrated with an intelligent chatbot built using **n8n Automation**, **Google Gemini 2.5 Flash**, and **Google Sheets**.

The chatbot provides automated customer support by answering product-related queries using information from the Google Sheets knowledge base.

---

## 📌 Project Overview

This project was developed to create an intelligent customer support system for an E-Commerce website.

First, a responsive **E-Commerce website** was developed using **HTML5, CSS3, and JavaScript**. The website includes product listings, shopping cart, and contact pages.

After completing the website, an **AI-powered chatbot workflow** was built in **n8n**. The workflow uses:

- Chat Trigger
- Google Sheets
- JavaScript Code Node
- AI Agent with Google Gemini 2.5 Flash
- Simple Memory

Google Sheets acts as the chatbot's **knowledge base**, storing product information such as:

- Product names
- Descriptions
- Features
- Prices
- Stock availability
- FAQs

Finally, the chatbot was integrated into the E-Commerce website, allowing users to ask questions about products and receive AI-generated responses directly on the website.

---

## ✨ Features

- 🤖 AI-powered customer support
- 🌐 Responsive E-Commerce website
- 💬 Real-time chatbot responses
- 📊 Google Sheets knowledge base
- 🔍 Product search
- 💲 Product price information
- 📦 Stock availability
- ⭐ Product descriptions and features
- ❓ Frequently Asked Questions (FAQs)
- 🧠 Conversation memory using Simple Memory
- ⚡ Automated workflow with n8n
- 🔗 Website and chatbot integration

---

## 🛠️ Tech Stack

- 💻 HTML5
- 🎨 CSS3
- ⚡ JavaScript
- 🔄 n8n Automation
- 🤖 Google Gemini 2.5 Flash
- 📊 Google Sheets

---

## 🔄 n8n Workflow

The chatbot workflow consists of the following components:

1. **Chat Trigger** – Receives user messages.
2. **Google Sheets** – Retrieves product and FAQ information.
3. **JavaScript Code Node** – Processes and formats the retrieved information.
4. **AI Agent** – Uses Google Gemini 2.5 Flash to generate responses.
5. **Simple Memory** – Maintains conversation context.

### Workflow

`Chat Trigger → Google Sheets → JavaScript Code → AI Agent`

The AI Agent uses **Google Gemini 2.5 Flash** as the chat model and **Simple Memory** for conversation context.

---

## 🚀 How It Works

1. Users visit the E-Commerce website.
2. Users interact with the integrated AI chatbot.
3. The Chat Trigger starts the n8n workflow.
4. Google Sheets retrieves the relevant product data and FAQs.
5. The JavaScript Code Node processes the retrieved information.
6. The AI Agent powered by Google Gemini 2.5 Flash generates the response.
7. Simple Memory maintains conversation context.
8. The chatbot displays the response directly on the website.

---

## 🌐 Live Demo

🚀 **Live Website:** [View Live Website](https://maryamillahi.github.io/ai-ecommerce-chatbot/)

### 🎥 Demo Video

https://github.com/user-attachments/assets/0df0f3ef-191f-4df3-bdc2-0465683b4920

---

## 🚀 Deployment

The E-Commerce website is deployed using GitHub Pages.

The AI chatbot backend is powered by an n8n workflow and currently runs locally during development. The exported n8n workflow is included in this repository for demonstration and reproducibility.

---

## 🖥️ Website Screenshots

### 🏠 Home Page

![E-Commerce Home Page](website-home.png)

### 🛍️ Products Page

![Products Page](products-page.png)

### 🛒 Cart Page

![Cart Page](cart-page.png)

### 📩 Contact Page

![Contact Page](contact-page.png)

### 🤖 AI Chatbot Integration

The AI chatbot is integrated directly into the E-Commerce website to provide automated customer support.

![Chatbot Integration](chatbot-integration.png)

### 📊 Google Sheets Knowledge Base

Google Sheets is used as the chatbot's knowledge base for storing product information, prices, stock availability, features, and FAQs.

![Google Sheets Knowledge Base](google-sheets-knowledge-base.png)

### ⚙️ n8n Workflow

The chatbot automation workflow is built using n8n.

![n8n Workflow](n8n-workflow.png)

---

## 👩‍💻 Developed By

**Maryam Illahi**

AI Automation Developer | n8n Developer | AI Chatbots | Google Gemini | Workflow Automation

⭐ If you like this project, feel free to give it a **Star**.
