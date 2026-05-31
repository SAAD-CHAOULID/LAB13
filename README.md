# 🔓 LAB 13 — Root Detection Bypass with Objection

> **Objective:** Bypass root detection in Android applications using **Objection**, a runtime mobile exploration toolkit powered by Frida.

---

## 🛠️ Environment Setup

### Installing Objection

<img width="714" alt="Objection Installation" src="https://github.com/user-attachments/assets/38763a61-2d6a-4461-8ed5-7727a6362131" />

### Launching Objection

<img width="1364" alt="Objection Launch" src="https://github.com/user-attachments/assets/14004e88-c8cc-425d-9161-f2cb15589656" />

---

## ✅ Result — Root Successfully Bypassed

Using Objection's built-in root detection bypass command, the application's root check was successfully circumvented.

```bash
android root disable
```

<img width="361" alt="Root bypass successful" src="https://github.com/user-attachments/assets/610e026c-73c5-4908-b558-e99c11626ddf" />

> ✅ **Result:** Root detection bypassed successfully. The application proceeded normally as if running on a non-rooted device.

---

## 📚 Tools Used

| Tool      | Purpose                                          |
|-----------|--------------------------------------------------|
| Objection | Runtime mobile exploration & bypass toolkit      |
| Frida     | Underlying instrumentation engine for Objection  |
| ADB       | Android Debug Bridge for device communication    |

---
