# 🏗️ Azure AI Architecture Overview

This outlines the data flow and service interactions for an event-driven AI application hosted on Azure.

---

## 🔐 Flow 2: User Authentication

1. 👤 **User**
2. 📱 **Client App**
    - Sends authentication request to:
3. 🚪 **API Gateway**
    - Forwards request to:
4. 🔑 **Authentication**
    - Validates against:
5. 🗄️ **Cosmos DB (Users)**
    - Returns JWT back to client via API Gateway

---

## ☁️ Flow 3: Synchronous File Upload

1. 👤 **User**
2. 📱 **Client App**
    - Uploads file to:
3. 🚪 **API Gateway**
    - Streams file to:
4. 📦 **Blob Storage**
    - Returns file URI
5. API Gateway saves metadata to:
6. 🗄️ **Cosmos DB (Meta)**

---

## 📂 Flow 4: Synchronous File Retrieval

1. 👤 **User**
2. 📱 **Client App**
    - Requests file from:
3. 🚪 **API Gateway**
    - Fetches metadata from:
4. 🗄️ **Cosmos DB (Meta)**
    - Gets file URI
5. API Gateway generates secure link to:
6. 📦 **Blob Storage**
    - Client downloads via secure link

---

## 🤖 Flow 5: Asynchronous AI Task

1. 👤 **User**
2. 📱 **Client App**
    - Submits job to:
3. 🚪 **API Gateway**
    - Enqueues job in:
4. ✉️ **Azure Service Bus**
    - Triggers:
5. ⚡ **Azure Function (AI Worker)**
    - Calls:
6. 🧠 **MCP Host**

---

## 🧠 Flow 6: Background AI Processing

1. ⚡ **Azure Function (AI Worker)**
    - Uses 🔤 **Speech Service**
    - Queries 🔍 **Azure AI Search**
    - Reads/Writes 🗄️ **Cosmos DB (Meta)**
    - Stores/Retrieves from 📦 **Blob Storage**

---

## 🔔 Flow 7: Job Completion Notification

1. ⚡ **Azure Function (AI Worker)**
    - Signals:
2. 🔔 **Notification Service**
    - Sends real-time update to:
3. 📱 **Client App**

---

💡 _This architecture separates synchronous user flows from asynchronous AI workloads, optimizing responsiveness and scalability._
