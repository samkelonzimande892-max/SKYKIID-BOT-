# 𝗦𝗞𝗬𝗞𝗜𝗜𝗗 𝗕𝗢𝗧 — Setup Guide

## Requirements
- Node.js v16 or higher
- A WhatsApp account (the bot number)

---

## Setup Steps

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Your Phone Number
Open `index.js` and change line 6:
```js
const phoneNumber = '27673542252'; // Your full number with country code, no + sign
```

### 3. Choose Auth Method
In `index.js` line 5:
- `const usePairingCode = true;`  → Uses a **Pairing Code** (recommended, no QR scan needed)
- `const usePairingCode = false;` → Uses a **QR Code** (scan with WhatsApp)

### 4. Start the Bot
```bash
node index.js
```
or
```bash
npm start
```

---

## Commands

| Command | Description |
|---------|-------------|
| `.alive` | Shows owner info and bot status |
| `.menu` | Shows all available commands |
| `.ai` | AI / GPT chat |
| `.anime` | Anime stickers/GIFs |
| `.antibadword` | Toggle bad word filter |
| `.anticall` | Block incoming calls |
| `.antidelete` | Show deleted messages |
| `.antilink` | Block links in groups |
| `.antitag` | Block mass tagging |
| `.ban` | Ban a user from group |
| `.chatbot` | Toggle chatbot mode |
| `.compliment` | Send a compliment |
| `.delete` | Delete a message |
| `.demote` | Demote a group admin |
| `.facebook` | Download Facebook video |
| `.goodbye` | Toggle goodbye messages |
| `.goodnight` | Send goodnight message |
| `.groupinfo` | Show group information |
| `.groupmanage` | Manage group settings |
| `.mute` | Mute a user |
| `.owner` | Show owner contact |
| `.tagall` | Tag all group members |
| `.tagnotadmin` | Tag non-admin members |
| `.take` | Steal a sticker |
| `.unmute` | Unmute a user |

---

## Pairing Code Method (Recommended)
1. Set `usePairingCode = true` and enter your number
2. Run `node index.js`
3. A **8-digit pairing code** will appear in the terminal
4. Open WhatsApp → Linked Devices → Link a Device → Enter code manually

## QR Code Method
1. Set `usePairingCode = false`
2. Run `node index.js`
3. Scan the QR code shown in the terminal with WhatsApp

---

> ᎷᏒＤƖ𝞔Η𝔸ᏒＤ | 𝑯บ𝑩
