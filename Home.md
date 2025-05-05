# 🏥 HealthPlus – Micro SaaS Android App

**HealthPlus** is a modern, cloud-connected Android application that helps users stay healthy, safe, and informed. Developed as part of the *Advanced DevOps Practices for Enterprise-Scale Micro SaaS Development* course (IT31023), the app integrates essential health utilities with real-time APIs and Firebase backend services.

---

## 📌 About This Wiki

This documentation is structured according to the **Divio documentation system**, which separates content into 4 major types:

| 📘 Type           | Description                                                  |
|-------------------|--------------------------------------------------------------|
| **Tutorials**     | Step-by-step guides for completing specific user workflows   |
| **How-To Guides** | Practical instructions to solve specific problems            |
| **Reference**     | Technical specifications, APIs, database schema              |
| **Explanations**  | Background on decisions, design rationale, architecture      |

Use the side menu to navigate through each section.

---

## 📲 App Features

- 🔐 **Firebase Authentication**: Secure login, registration, and password reset
- 📊 **BMI Calculator**: Calculates Body Mass Index using height & weight
- 🌫 **Air Quality Index (AQI)**: Real-time city-based AQI using API Ninjas
- 🍎 **Nutrition Info**: Food-based calorie and macro lookup via CalorieNinjas API
- 🚑 **Emergency Info Center**:
  - Store blood type, allergies, medications
  - Save editable emergency contact details (stored on Firebase)
- ⚙️ **Settings Page**: Update name, password, birthday

---

## 🛠 Tech Stack

- Android (Java, ViewBinding)
- Firebase Auth + Realtime Database
- GitHub Actions CI/CD Pipeline
- External APIs (Nutrition & AQI from API Ninjas)
- Secure API Key management with `local.properties`

---

## 🚀 DevOps Practices Implemented

This project incorporates several enterprise-grade DevOps practices:

- 🔁 **CI/CD with GitHub Actions**
- 🛡️ **API key management** with `.gitignore`
- 🧪 **Unit testing, linting, and build automation**
- 🏗️ **Branch protection rules & PR templates**
- 📈 **Monitoring & observability documentation**
- 🧾 **Infrastructure-as-Code (IaC) templates**

---

## 📚 Documentation Index

- 📘 [Tutorials](./Tutorials)
- 🛠 [How-To Guides](./How-To-Guides)
- 📑 [Reference Docs](./Reference)
- 🧠 [Explanations](./Explanations)

---

## 👨‍💻 Developer Notes

- All API keys are kept secure via `.gitignore`
- All personal health data is scoped to authenticated users in Firebase
- CI/CD badges are visible on the repository homepage
- Documentation files follow [OpenAPI 3.0](https://swagger.io/specification/) and best DevOps practices

---

## 📅 Course Information

- **Course:** System Administration & Maintenance (IT31023)
- **Intake:** 11 – Year 3 Semester 1
- **Student:** Supun Jayawardana

---

For any technical issues, see our [How-To Guides](./How-To-Guides). For deeper understanding, visit the [Explanations](./Explanations) section.

---
