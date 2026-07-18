# SECURE CLOUD-INTEGRATED MOBILE APPLICATION FOR ELECTRONIC HEALTH RECORDS

<p align="center">
  <img src="https://img.shields.io/badge/Language-Java-orange?style=for-the-badge&logo=java" alt="Java">
  <img src="https://img.shields.io/badge/Language-Kotlin-purple?style=for-the-badge&logo=kotlin" alt="Kotlin">
  <img src="https://img.shields.io/badge/AI%2FML-TensorFlow%20Lite-blue?style=for-the-badge&logo=tensorflow" alt="TensorFlow">
</p>

<p align="center">
  <b>A secure, intelligent, and cloud-integrated Android application for modern Electronic Health Record (EHR) management.</b>
</p>

---

##  Overview

**SecureEHR** is a secure cloud-integrated mobile Electronic Health Record (EHR) management system designed to improve the accessibility, security, and intelligence of healthcare data.

The application enables patients, doctors, and laboratory technicians to securely manage and access medical information through a role-based healthcare ecosystem. The system combines **multi-layer security, cloud technology, artificial intelligence, machine learning, OCR, biometric authentication, and intelligent health data management**.

SecureEHR aims to provide a secure and user-friendly solution for storing, managing, analyzing, and sharing electronic health records while protecting sensitive patient information.

---

##  Objectives

* Secure sensitive electronic health records
* Provide role-based access to healthcare data
* Enable patients to manage their medical records
* Allow doctors to securely access patient information
* Enable laboratories to upload medical reports
* Extract information from medical reports using OCR
* Detect abnormal medical values using machine learning
* Improve healthcare accessibility through cloud integration
* Protect patient data using multiple security layers

---

##  User Roles

###  Patient

Patients can:

* Manage their personal health profile
* View medical history
* Access prescriptions
* View laboratory reports
* Manage appointments
* Receive medicine reminders
* Generate and scan secure QR-based patient identification
* Use AI-assisted health analysis
* Access emergency contacts
* Find nearby hospitals
* Manage their health information securely

  <img width="250" height="473" alt="Picture4" src="https://github.com/user-attachments/assets/9f028dc1-17f8-4f5b-a230-bfd08812d55d" />


###  Doctor

Doctors can:

* Access authorized patient health records
* Review medical history
* View laboratory reports
* Upload prescriptions
* Manage appointments
* Provide medical feedback
* Monitor patient information securely

###  Laboratory Technician

Laboratory technicians can:

* Upload patient laboratory reports
* Associate reports with patients using secure identification
* Upload medical documents securely

Laboratory technicians cannot access unauthorized patient medical records.

<img width="250" height="473" alt="Picture2" src="https://github.com/user-attachments/assets/f62abac0-6398-406d-be28-f40cf8fe355e" />

---

#  Multi-Layer Security Architecture

SecureEHR implements a multi-layer security model to protect sensitive healthcare information.

### 1️⃣ Firebase Authentication

Secure user authentication and account management.

### 2️⃣ Role-Based Access Control (RBAC)

Access permissions are determined based on user roles:

* Patient
* Doctor
* Laboratory Technician

### 3️⃣ SHA-256 UID Hashing

Patient identifiers are securely hashed to reduce direct exposure of sensitive identification information.

### 4️⃣ Biometric Authentication

Biometric verification provides an additional authentication layer for sensitive operations.

### 5️⃣ Screen Capture Protection

Screenshot and screen-recording restrictions help prevent unauthorized copying of sensitive medical information.

Additional security mechanisms include:

* AES-based data protection
* Secure cloud communication
* Firebase Security Rules
* Permission-based data access
* Secure QR-based patient identification
<img width="250" height="473" alt="Picture5" src="https://github.com/user-attachments/assets/15112173-dd4f-4b4f-9dd7-79cc8320e419" />

---

#  AI, Machine Learning & OCR

SecureEHR integrates intelligent technologies to assist in medical data management.

##  OCR-Based Medical Report Extraction

The system uses **Google ML Kit Text Recognition** to extract text from medical reports.

The extracted data can be processed to identify:

* Test names
* Medical values
* Reference ranges
* Abnormal results

##  ML-Assisted Abnormal Value Detection

The system analyzes extracted medical values and identifies abnormal results.

Results can be categorized as:

* 🟢 Normal
* 🟡 High Risk
* 🔴 Abnormal / Critical

This helps users better understand laboratory reports and supports healthcare professionals in reviewing patient information.

> ⚠️ The system is designed as a healthcare assistance tool and does not replace professional medical diagnosis.

---

#  Core Features

* 🔐 Secure user authentication
* 👥 Role-Based Access Control
* 🏥 Electronic Health Record management
* 📋 Medical history management
* 💊 Prescription management
* 🧪 Laboratory report management
* 📄 OCR-based medical report extraction
* 🤖 AI-assisted health analysis
* 🧠 ML-based abnormal value detection
* 📅 Appointment management
* ⏰ Medicine reminders
* 📱 QR-based patient identification
* 🧬 Biometric authentication
* ☁️ Cloud data synchronization
* 📞 Emergency contact access
* 🏥 Nearby hospital finder
* 📊 Health analytics dashboard
* 🛡️ Screenshot and screen-recording protection

---

# 🔄 System Workflow

```text
User Registration
        ↓
Authentication
        ↓
Role Identification
        ↓
Role-Based Access Control
        ↓
Secure Health Data Management
        ↓
Cloud Database Synchronization
        ↓
AI / OCR / ML Processing
        ↓
Secure Health Information Access
```

---

#  System Architecture

<img width="624" height="298" alt="Picture111" src="https://github.com/user-attachments/assets/8a7b7d22-9bb5-4243-9b1d-8c1bcc341e28" />


---

#  Technology Stack

##  Mobile Development

* Java
* Kotlin
* Android Studio
* XML
* Android SDK

##  Backend & Cloud

* Firebase Authentication
* Firebase Firestore
* Firebase Realtime Database
* Firebase Storage
* Firebase Security Rules

##  AI & Machine Learning

* TensorFlow Lite
* Google ML Kit
* OCR
* Machine Learning-based medical value analysis

##  Security

* AES Encryption
* SHA-256 Hashing
* Biometric Authentication
* Role-Based Access Control
* Screenshot and Screen Recording Prevention

##  Development Tools

* Git
* GitHub
* Android Studio
* Firebase Console

#  Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Arghya-Bose/Secure_EHR_Mobile_App.git
```

### 2. Open the Project

Open the project using **Android Studio**.

### 3. Configure Firebase

1. Create or select a Firebase project.
2. Add your Android application.
3. Download the `google-services.json` file.
4. Place it inside the `app/` directory.
5. Configure the required Firebase services.

### 4. Build and Run

Sync Gradle and run the application on an Android device or emulator.

---

#  Security Notice

This project uses Firebase and cloud services. Before deploying the application:

* Never commit private API keys or credentials
* Do not expose sensitive Firebase configuration
* Configure Firebase Security Rules properly
* Protect production database access
* Use secure authentication methods
* Avoid storing sensitive credentials directly in source code

---

#  Project Contributions

SecureEHR demonstrates the integration of:

* Mobile application development
* Cloud computing
* Healthcare data management
* Artificial intelligence
* Machine learning
* OCR technology
* Blockchain-inspired security principles
* Biometric authentication
* Role-Based Access Control

The project focuses on addressing challenges related to **healthcare data privacy, secure medical record management, intelligent report analysis, and accessible digital healthcare services**.

---

#  Future Enhancements

* Advanced AI-based health risk prediction
* Improved medical report classification
* Doctor-patient video consultation
* Integration with wearable healthcare devices
* Advanced healthcare analytics
* Blockchain-based medical record verification
* Interoperability with healthcare systems
* Multilingual healthcare assistance
* Improved cloud scalability
* Advanced medical chatbot capabilities

---

#  Author

**Arghya Bose**

Computer Science and Engineering Graduate
Android Developer | Software Developer | AI/ML Enthusiast | Blockchain Developer

### 🔗 Connect With Me
* LinkedIn: [ARGHYA BOSE](https://www.linkedin.com/in/arghya--bose/))
* GitHub: [Arghya-Bose](https://github.com/Arghya-Bose)
* Repository: [SecureEHR Mobile App](https://github.com/Arghya-Bose/Secure_EHR_Mobile_App)

--

##  Support

If you find this project useful or interesting, please consider giving it a ⭐ on GitHub!

---

##  License

This project is developed for educational, research, and software development purposes.
