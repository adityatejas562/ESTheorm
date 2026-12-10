# ESTheorm Quick Installation Guide

Applies to ESTheorm version 3.0.5.

Follow these steps in order to install ESTheorm and open it in your browser.

## Before you start

- 64-bit Windows 10 (21H2 or later), Windows 11, or a Windows Server edition that supports WSL2
- Virtualization enabled in BIOS/UEFI
- Docker Desktop not installed
- MongoDB installed, running, and accepting connections on the server's network IP (port 27017)
- Internet access during installation
- Administrator rights on the server
- From EnergiSpeak: the installer, your services file (`.enc`), and your purchaser ID and password

Open PowerShell as administrator, run these two commands, then restart the server:

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

## Step 1: Install

1. Run the ESTheorm installer and approve the administrator prompt.
2. Choose the installation folder and finish.
3. Open **ESTheorm** from the desktop shortcut.
4. Click **Auto Setup — Launch ESTheorm**, then **Auto Setup — Install & Start ESTheorm**.
5. Wait for setup to finish. If it asks for a restart, restart, open ESTheorm and run Auto Setup again.

Setup is complete when the app shows **ESTheorm Live**.

## Step 2: Activate your licence

1. On the **License** page, click **Load services file (.enc)** and select your file.
2. Click **Generate Request File**.
3. Send the request to EnergiSpeak. If it was not sent automatically, click **Send Request**.
4. When you receive your `.key` file, upload it under **Step 2 - Activate With Your Key**.
5. When you see **Product Activated**, click **Continue**.

## Step 3: Create the administrator account

1. Click **Admin Login**.
2. Enter your purchaser ID and password.
3. Enter the administrator's details.
4. Enter the one-time code sent to the email address you gave.

## Step 4: Start ESTheorm

1. Open the **Manage** page and click **Run**.
2. Wait for it to finish. The first run takes longer because it downloads the services.
3. Check on the **Control Panel** page that the services are running.
4. In a browser, open `http://<server-IP>:3000` and sign in with your ESTheorm user account.

**Keep it running:** closing the window leaves ESTheorm running in the system tray. Choosing **Quit ESTheorm** from the tray stops all services.

## Need help

Contact EnergiSpeak at es@energispeak.co.in.
