# 🛠️ Setup Guide

This page documents how to set up the development environment for the **Gilles & Marie Family Calendar App (GMC)**.

---

## 📋 System Information

| Item               | Spec / Info                              |
|:------------------|:-----------------------------------------|
| OS                 | Ubuntu LTS 24.04 (Xorg)                  |
| Shell              | Bash (default Ubuntu terminal)           |
| Flutter SDK        | Downloaded from [flutter.dev](https://flutter.dev) |
| Code Editor        | VS Code with Flutter & Dart extensions   |
| Version Control    | Git + GitHub                             |
| Emulator (Optional)| Android Studio (if mobile emulation is needed) |

---

## 📦 Required Tools

- **Flutter SDK**
- **VS Code** (or Android Studio if you need mobile builds)
- **Git**
- (Optional) **Android Studio** for Android SDK/emulator

---

## 📜 Installation Steps

### 1️⃣ Install Flutter SDK

- Downloaded directly from [Flutter’s official site](https://flutter.dev/docs/get-started/install/linux).

- Followed Flutter’s [Linux install guide](https://flutter.dev/docs/get-started/install/linux) and added the SDK to the system PATH.

### 2️⃣ Install VS Code

```bash
sudo snap install code --classic
```

### 3️⃣ Android Studio

- Downloaded directly from https://developer.android.com/studio.

```bash
flutter doctor
```
- Solve any recurrent Problems

### 4️⃣ get Repo
```bash
#move to directory where you want to have the file
cd ~/Desktop/
git clone https://github.com/gi88785/gmc
# If you also want to help modify the wiki
git clone https://github.com/gtbang/gmc.wiki.git
```



