
# Multi-App White Label Architecture (React Native)

This project is a **multi-app white-label React Native architecture** designed to support multiple tenants (brands) from a single codebase.

[A Complete Guide to Build a Multi-App White Label Architecture in React Native.](https://www.sevensquaretech.com/multi-app-white-label-architecture-react-native-with-github-code)
---

## 🚀 Tech Stack
- **React Native** 0.77.0
- **React** 18.3.1
- **React Navigation** (Native Stack & Bottom Tabs)
- **TypeScript**
- **Metro**
- **Jest** for testing
- **ESLint & Prettier** for code quality

---

## 📂 Project Purpose
This architecture allows you to:
- Build multiple branded apps from one codebase
- Switch tenants using configuration scripts
- Reduce duplication and maintenance cost
- Easily scale for new clients/apps

---

## 📦 Installation

### 1️⃣ Install dependencies
```bash
npm install
```

### 2️⃣ iOS setup
```bash
cd ios
pod install
cd ..
```
Or use:
```bash
npm run pod
```

---

## ▶️ Running the App

### Android
```bash
npm run android
```

### iOS
```bash
npm run ios
```

### Start Metro (reset cache)
```bash
npm run start
```

---

## 🧹 Tenant Management

### Clean tenant configuration
```bash
npm run clean
```

### View current tenant
```bash
npm run who
```

Tenant logic is managed via:
```
scripts/configure_tenant.sh
tenant-config.js
```

---

## 🧪 Testing
```bash
npm run test
```

---

## 🔍 Linting
```bash
npm run lint
```

---

## 🛠 Node Version
- Requires **Node.js >= 18**

---

## 📁 Key Dependencies
- `@react-navigation/native`
- `@react-navigation/native-stack`
- `@react-navigation/bottom-tabs`
- `react-native-safe-area-context`
- `react-native-screens`
