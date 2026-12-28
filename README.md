# 🌹 Ocaly

### Simple. Secure. Peer-to-Peer.

**Ocaly** is a cross-platform desktop application designed to make file sharing between devices simple, fast and secure.

Create a session, share your connection code, connect another device and transfer files directly — without uploading them to a traditional cloud storage service.

---

## 📸 Screenshot

![Ocaly main interface](docs/screenshots/ocaly-main-window.png)

---

## ✨ Features

### 🔗 Easy Device Connection
- **Create a Session:** Start a new file-sharing session with one click.
- **Join a Session:** Connect to another device using a simple connection code.
- **Server Status:** Check whether the signaling server is online directly from the interface.
- Simple and intuitive connection workflow.

### 📁 File & Folder Sharing
- Send individual files to another connected device.
- Select entire folders for convenient transfers.
- Designed for sharing files between your own devices or with other people.
- Incoming file data is written directly to disk during reception.

### ⚡ Peer-to-Peer Technology
- Direct device-to-device file transfers.
- A signaling server helps devices establish their connection.
- No traditional cloud file storage is required for transfers.
- Designed to reduce unnecessary intermediary steps.

### 🔐 End-to-End Encryption
- Transfers use Ocaly's end-to-end encryption implementation.
- Designed to protect file contents during transmission.
- Your files are not intended to be stored on the signaling server.

### 📦 Large File Support
- Configured maximum file size: **250 GiB per file**.
- Equivalent to 268,435,456,000 bytes.
- Incoming data is written to disk during reception to avoid holding the entire file in memory.

*Actual transfer success depends on network conditions, available disk space, device resources and other technical limitations.*

### 🌹 Hidden Easter Egg
- Ocaly includes a little secret.
- Click the Ocaly logo **15 times** to unlock a hidden video!

---

## 🖥️ Supported Platforms

| Platform | Distribution |
|---|---|
| Windows | `.exe` installer |
| macOS | `.dmg` disk image |

### macOS Notice
Automatic updates on macOS are not currently available.

The macOS application may also require additional approval steps from Gatekeeper because it is not currently signed and notarized with an Apple Developer ID certificate.

---

## 🚀 Getting Started

1. Download and install Ocaly on both devices.
2. Open Ocaly on the device you want to send files from.
3. Click **Create a session**.
4. Share the generated connection code with the receiving device.
5. On the second device, enter the connection code.
6. Click **Join**.
7. Select the files or folder you want to transfer.
8. Enjoy sharing!

---

## 📥 Download

Get the latest version of Ocaly from the official GitHub Releases page:

**[Download Ocaly](https://github.com/vilian743/Ocaly/releases)**

---

## 🛠️ Build From Source

### Requirements

- Node.js
- npm
- Git

### Clone the repository

```bash
git clone https://github.com/vilian743/Ocaly.git
cd Ocaly
```

### Install dependencies

```bash
npm install
```

### Run the application

```bash
npm start
```

### Build for Windows

```bash
npm run build
```

### Build for macOS

Run the following command on a Mac:

```bash
npx electron-builder --mac dmg
```

Build files are generated in the `dist/` directory.

---

## 🧰 Technologies

Ocaly is built using:

- **Electron** — Cross-platform desktop application framework.
- **Node.js** — Application runtime.
- **Socket.IO** — Signaling and connection coordination.
- **Peer-to-Peer networking** — Direct device communication.
- **End-to-End Encryption** — Protection of transferred file contents.

---

## 🌐 Links

- **GitHub Repository:** https://github.com/vilian743/Ocaly
- **Latest Releases:** https://github.com/vilian743/Ocaly/releases

---

## ❤️ A Special Message

*"Life is so simple whis a HELL YEAHH"*

Made with 🌹 and a little bit of chaos.

**Enjoy sharing with Ocaly!**
