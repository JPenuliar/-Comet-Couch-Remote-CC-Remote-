# 🛸 Comet Couch Remote (CC‑Remote)

A lightweight middleware bridge that allows you to **remote‑control Comet Desktop from Comet Mobile** using **Node.js** and **Puppeteer**.

CC‑Remote turns your mobile device into a smart remote for your PC/TV running Comet Browser.

---

## 🏗️ Architecture

CC‑Remote is built on a simple 3‑layer design:

### 🖥️ 1. Display (Desktop)
- A **Comet Browser** instance running in **debug mode** on your PC or TV.
- This allows Puppeteer to attach and control it remotely.

### 🔄 2. Bridge (Middleware)
- A **Node.js server** running on the same desktop device.
- Accepts HTTP commands from the mobile client.
- Uses **Pupp Browser.

### 📱 3. Controller (Mobile)
- A **web‑based remote control UI** opened inside **Comet Mobile**.
- Sends control commands (navigation, scrolling, actions) to the bridge.

---

## 🛠️ Prerequisites

Before you start, ensure you have:

- **Node.js** installed on your Desktop/PC  
- **Comet Browser** installed on both Desktop and Mobile  
- **Both devices connected to the same Wi‑Fi network**

---

## 🚀 Quick Start (Coming Soon)
Documentation for setup and installation will be added as the project evolves.

---

## 📜 License
MIT License (or update if different)

---

## 🤝 Contributing
PRs and suggestions are welcome!  
Open an issue if you have ideas or feature requests.
