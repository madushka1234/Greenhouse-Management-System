# 🌿 Automated Greenhouse Management System (AGMS)

## 📌 Overview

Automated Greenhouse Management System (AGMS) is a cloud-native, microservice-based application designed to monitor and control greenhouse environments using real-time IoT data. The system integrates with an external IoT provider to collect temperature and humidity readings and automatically trigger actions based on predefined rules, enabling efficient and intelligent greenhouse management.

---

## 🎯 Features

* 🌡️ Real-time temperature & humidity monitoring  
* 🤖 Rule-based automation (Fan / Heater control)  
* 🏡 Zone management with configurable environmental thresholds  
* 🌱 Crop lifecycle tracking (Seedling → Vegetative → Harvested)  
* 🔐 Secure API access using JWT authentication  
* ⚡ Microservice architecture with service discovery  

---

## 🏗️ System Architecture

### 🔹 Infrastructure Services

* **Config Server** – Centralized configuration management  
* **Eureka Server** – Service discovery  
* **API Gateway** – Centralized routing and security  

### 🔹 Domain Microservices

* **Zone Service (8081)** – Manage greenhouse zones and thresholds  
* **Sensor Service (8082)** – Fetch IoT data and forward it for processing  
* **Automation Service (8083)** – Rule engine for decision making  
* **Crop Service (8084)** – Manage crop lifecycle  

---

## ⚙️ Technologies Used

* **Backend:** Spring Boot, Spring Cloud  
* **Security:** JWT Authentication  
* **Communication:** REST APIs / OpenFeign  
* **Config Management:** Spring Cloud Config  
* **Service Discovery:** Netflix Eureka  
* **API Testing:** Postman  

---

## 🔗 External IoT API

* Base URL: `http://104.211.95.241:8080/api`  
* Provides real-time temperature and humidity data  
* Requires JWT authentication  

---

## 🚀 How to Run the Project

### 1️⃣ Start Infrastructure Services

1. Start **Config Server**  
2. Start **Eureka Server**  
3. Start **API Gateway**  

### 2️⃣ Start Microservices

4. Start **Zone Service**  
5. Start **Sensor Service**  
6. Start **Automation Service**  
7. Start **Crop Service**  

---

## 🔄 System Workflow

1. Sensor Service fetches IoT data at regular intervals (every 10 seconds)  
2. The data is sent to the Automation Service  
3. Automation Service evaluates the data against zone thresholds  
4. Appropriate actions are triggered (Fan ON / Heater ON)  
5. System logs are stored and can be monitored  

---

## 📬 API Testing

* Import the provided **Postman Collection (.json)**  
* Test all endpoints through the **API Gateway**  

---

## 📊 Eureka Dashboard

📷 Screenshot available in the `/docs` folder showing all services running (Status: UP)

---

## 📁 Project Structure

```
AGMS/
 ├── config-server/
 ├── eureka-server/
 ├── api-gateway/
 ├── zone-service/
 ├── sensor-service/
 ├── automation-service/
 ├── crop-service/
 └── docs/
```

---

## 👨‍💻 Author

**Madushka Sri Sandesh**  
Software Engineering Undergraduate  

---

## 📜 License

This project is developed for academic purposes.