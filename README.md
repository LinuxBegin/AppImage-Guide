# AppImage-Guide
The perfect guide for beginners who want to run cross platform apps on Linux that use the infamous "AppImage" file format

# 🐧 Beginner’s Guide to Using AppImages Properly on Linux
## (With AM + Gear Lever + AppImage Pool — The Clean Way)

This guide explains how to **run AppImage applications correctly on Linux**, using a **shared, organized setup** that makes AppImages feel **native, clean, and manageable**.

It is based on a **real, proven workflow** using:
- AM (AppImage Manager)
- Gear Lever
- AppImage Pool

---

## 1️⃣ What Is an AppImage?

An **AppImage** is a portable Linux application format:
- One file = one app
- No system dependencies required
- Works across most distributions
- Easy to remove (delete one file)

---

## 2️⃣ The Problem Beginners Face ❌

Most beginners:
- Leave AppImages in `Downloads`
- Run them manually
- Have no menu entries
- Lose track of updates
- End up with clutter

This guide fixes **all of that**.

---

## 3️⃣ The Correct Strategy ✅ (Important)

We will:
- Use **ONE central AppImage directory**
- Make **AM and Gear Lever point to the same place**
- Let **AM manage AppImages**
- Let **Gear Lever integrate them**
- Optionally browse them with **AppImage Pool**

---

## 4️⃣ Create the Central AppImage Directory 📁

Create **one folder** for all AppImages:

```bash
mkdir -p ~/AppImages
```
---

## 5. Installing the neccessary apps:

A) Gear lever: Can be installed via [Flathub](https://flathub.org/en/apps/it.mijorus.gearlever) and copy-pasting the install link via the terminal
B) AM (AppImage Manager): visit this official [page](https://github.com/ivan-hc/AM?tab=readme-ov-file#installation)

---

## 6. Using Gear Lever
1. Move the downloaded AppImage into the AppImages folder
2. Right-click on it and open with gear lever

---

## 7. Using AM
1. Open the terminal
2. Search for the app by typing `am list | grep pacakagename (or the first letters of the app)`
3. Enter the password when prompted

---

**NOTE: You must manually update apps installed via AM with the `am update` command. and more importantly, do not at all costs install AppMan**
