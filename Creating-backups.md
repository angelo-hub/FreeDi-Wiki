In most cases a basic backup is totally sufficient and fine.<br>
However a full image backup never hurts and will help if you want to revert back to the the stock system...<br>
...for whatever insane reason you might have ;)

## Basic backup:

There are two ways to create a basic backup of your printer configuration:

### Method 1: SSH-based backup (Recommended - Quick & Easy)

This method is faster and less tedious than downloading files individually.

#### Step 1 — Create a backup archive on the printer

SSH into your printer:

```bash
ssh mks@PRINTER_IP
```

**Note:** The default password is `makerbase` (unless you have changed it)

Then run:

```bash
cd ~
tar czf klipper-config-backup.tar.gz klipper_config
```

You should now have:
```
/home/mks/klipper-config-backup.tar.gz
```

Verify the backup was created:

```bash
ls -lh klipper-config-backup.tar.gz
```

#### Step 2 — Download it to your computer

From your local machine (NOT inside SSH):

**On Mac/Linux:**

```bash
scp mks@PRINTER_IP:/home/mks/klipper-config-backup.tar.gz ~/Downloads/
```

**On Windows (PowerShell or Command Prompt):**

```powershell
scp mks@PRINTER_IP:/home/mks/klipper-config-backup.tar.gz %USERPROFILE%\Downloads\
```

Or in PowerShell:

```powershell
scp mks@PRINTER_IP:/home/mks/klipper-config-backup.tar.gz $env:USERPROFILE\Downloads\
```

**Note for Windows users:** Windows 10 (1809+) and Windows 11 include OpenSSH client by default. If `scp` command is not found, you can:
- Install OpenSSH: Settings → Apps → Optional Features → Add "OpenSSH Client"
- Or use [WinSCP](https://winscp.net/) (GUI application) to download the file from `/home/mks/klipper-config-backup.tar.gz`

If you're over Tailscale:

```bash
scp mks@100.x.y.z:/home/mks/klipper-config-backup.tar.gz ~/Downloads/
```

(Windows users: replace `~/Downloads/` with the Windows path shown above)

If SCP hangs or stalls, add legacy mode:

```bash
scp -O mks@PRINTER_IP:/home/mks/klipper-config-backup.tar.gz ~/Downloads/
```

(Windows users: replace `~/Downloads/` with the Windows path shown above)

#### Optional: One-liner that streams directly to your computer

No file is saved on the printer:

**On Mac/Linux:**

```bash
ssh mks@PRINTER_IP "tar czf - -C ~ klipper_config" > ~/Downloads/klipper-config-backup.tar.gz
```

**On Windows (PowerShell):**

```powershell
ssh mks@PRINTER_IP "tar czf - -C ~ klipper_config" | Set-Content -Path "$env:USERPROFILE\Downloads\klipper-config-backup.tar.gz" -Encoding Byte
```

Or using Command Prompt:

```cmd
ssh mks@PRINTER_IP "tar czf - -C ~ klipper_config" > %USERPROFILE%\Downloads\klipper-config-backup.tar.gz
```

#### Restore instructions

If you ever reflash or reinstall, restoring looks like:

**On Mac/Linux:**

```bash
scp ~/Downloads/klipper-config-backup.tar.gz mks@PRINTER_IP:/home/mks/
ssh mks@PRINTER_IP "tar xzf klipper-config-backup.tar.gz"
```

**On Windows:**

```powershell
scp %USERPROFILE%\Downloads\klipper-config-backup.tar.gz mks@PRINTER_IP:/home/mks/
ssh mks@PRINTER_IP "tar xzf klipper-config-backup.tar.gz"
```

Or in PowerShell:

```powershell
scp $env:USERPROFILE\Downloads\klipper-config-backup.tar.gz mks@PRINTER_IP:/home/mks/
ssh mks@PRINTER_IP "tar xzf klipper-config-backup.tar.gz"
```

That'll recreate the full `klipper_config` directory.

***

### Method 2: Browser-based backup

Use your favorite browser to access your printer.<br>
For the stock printer use the port 10088: http//YourPrintersIPaddess:10088<br>
For non stock printers no port (default 80): http//YourPrintersIPaddess


#### On Fluidd (eg. for the stock system)
![image](https://github.com/user-attachments/assets/45cec16f-24d1-4a99-8ba5-0dae18e8f21f)
1. Go to Config [1]
2. Right-Click on each file in the list [2]
3. Click download to save each file [3]<br>
4. Save it somewhere, where you can find it later ;)


#### On Mainsail
![image](https://github.com/user-attachments/assets/3f13d7f6-9036-4058-b3ec-4753a9ffcacb)
1. Go to Machine [1]
2. Check all the files in the config path [2]
3. Klick download to save the zip compressed config [3]
4. Save it somewhere, where you can find it later ;)


***
## Full image backup

1. Shutdown the printer and turn off the power via the switch on the back (or pull the plug).
2. Open the cover on the backside to get access to the mainboard.
3. Remove the two screws and detach the EMMC card:<br>
![image](https://github.com/user-attachments/assets/e7214313-a47c-49e1-9447-05c6b37a744a)
4. Use an EMMC card reader to connect it to your PC.
5. Open an imager software like Win32DiskImager and backup the entire EMMC by creating an *.img file:
![image](https://github.com/user-attachments/assets/7fe6c69c-62c4-4fac-b374-b71331954dbb)

## Next:
[Way B: Installation guide for stock systems](https://github.com/Phil1988/FreeDi/wiki/Installation-guide-for-fresh-systems) (recommended)<br>
[Way A: Installation guide for open armbian systems](https://github.com/Phil1988/FreeDi/wiki/Installation-guide-for-existing-systems)
