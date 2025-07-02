# 🛠️ Troubleshooting

Having issues using Quick Tools Launcher? Try the tips below to resolve common problems.

---

### 🧾 Problem: Commands not working or access denied

**Solution:**
- Make sure you’re running the tool as **Administrator**.  
  Right-click the `.bat` or `.exe` file → Select **Run as administrator**.

---

### 🖥️ Problem: Terminal opens and closes immediately

**Solution:**
- Launch the file from **Command Prompt** to see any error messages.
- The script may be encountering a missing file, command, or blocked access.
- Ensure it’s not blocked by Windows SmartScreen or antivirus software.

---

### ❗ Problem: Some tools don’t launch

**Solution:**
- Check if the tool is available in your Windows version. For example, some optional features are only available in **Pro** or **Enterprise** editions.
- Make sure system paths are not broken or overridden.

---

### 🔐 Problem: I can’t run the `.exe` version on a restricted computer

**Solution:**
- Try using the `.bat` version instead, which may be more compatible in environments with `.exe` restrictions.
- Alternatively, ask your system administrator to whitelist the tool.

---

### 🧩 Problem: Traceroute or ping not working

**Solution:**
- Your firewall or network settings may be blocking ICMP or certain commands.
- Try running from a different network or using `Run as Administrator`.

---

### 🆘 Still having trouble?

Open an issue on the [GitHub Issues page](https://github.com/DomainTyler/Quick-Tools-Launcher-by-DomainTyler/issues) and describe the problem. Include:
- Your version of Windows
- Whether you're using `.bat` or `.exe`
- Any error messages
