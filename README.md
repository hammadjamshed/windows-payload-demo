# Windows Reverse Shell Payload (Base64 Encoded) - Educational Purpose Only

This repository contains a **Base64-encoded reverse shell payload** for Windows, generated using the `msfvenom` tool in Kali Linux.

> ⚠️ **Disclaimer:** This project is created for **educational and ethical hacking** purposes only. Do not use this payload in any unauthorized or illegal activity. The author is not responsible for any misuse.

---

## 🔧 Payload Details

- **Payload Type:** windows/meterpreter/reverse_tcp  
- **Platform:** Windows  
- **Generated Using:** `msfvenom`  
- **Encoding:** Base64  
- **Format:** `.exe` (converted to Base64 text for safe upload)

---

## 🛠 How to Decode

To decode and reconstruct the payload from the base64 format, use the following command in a Linux terminal:

```bash
base64 -d payload_encoded.txt > payload.exe
