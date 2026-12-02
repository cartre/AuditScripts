
# Competition Security Audit Scripts

## Windows Audit

Run the following command in PowerShell:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Users\chowe\Downloads\audit.ps1"
```

Replace `chowe` with your Windows username if necessary.

## Linux Audit

### Step 1: Navigate to the Downloads folder

```bash
cd ~/Downloads
```

### Step 2: Give the script execution permissions

```bash
chmod +x Linux-Competition-Audit.sh
```

### Step 3: Run the audit script

```bash
sudo bash Linux-Competition-Audit.sh
```

### Step 4: Locate the audit report

If you cannot find the generated audit report, run:

```bash
ls -lh ~/Desktop
```

### Optional: Run a deep audit

```bash
sudo bash Linux-Competition-Audit.sh --deep
```

## Disclaimer

These scripts are designed for security auditing only. They do not automatically remediate vulnerabilities or modify security configurations.
