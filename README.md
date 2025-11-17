# Connect To Ubuntu From Windows

This tutorial provides a complete, step-by-step guide to accessing the **real physical desktop** of an Ubuntu 22.04 system from a Windows computer using **x11vnc**. Unlike RDP or GNOME's built-in screen sharing which often create separate virtual sessions or fail to mirror the active monitor x11vnc allows you to view and control **the exact same desktop that is displayed on the Ubuntu machine monitor**.

The guide covers everything from installation to secure configuration, including how to:

* Install x11vnc on Ubuntu
* Set a VNC password for secure access
* Detect the correct display number (`:0`, `:1`, etc.) used by the physical desktop
* Start x11vnc manually for testing
* Open the required firewall port (5900)
* Connect from Windows using a VNC viewer such as RealVNC, TightVNC, or UltraVNC
* Automatically launch x11vnc at system startup using a systemd service

Following this tutorial ensures a stable, reliable remote connection to Ubuntu that behaves exactly like TeamViewer or AnyDesk without needing third-party cloud services or losing access to the real session.

Below is a **clean, complete, A-to-Z tutorial** for connecting from **Windows to Ubuntu 22.04** and viewing the **real physical desktop** (the same one shown on the monitor), exactly like TeamViewer or AnyDesk.

This guide includes **installation, password setup, detecting display, running x11vnc, firewall setup, Windows connection, and automatic startup**.

---

# **1. Install x11vnc on Ubuntu**

Open a terminal on Ubuntu and run:

```bash
sudo apt update
sudo apt install x11vnc
```

x11vnc allows screen-sharing of the **active X11 session**, not a virtual one.

---

# **2. Create a VNC Password (one time)**

This password will protect your VNC connection:

```bash
x11vnc -storepasswd
```

This creates:

```
~/.vnc/passwd
```

---

# **3. Detect Your Real Desktop Display**

Before starting x11vnc, you must find which display your Ubuntu desktop is using.

Run:

```bash
echo $DISPLAY
```

Typical outputs:

* `:0` common when system boots directly to desktop
* `:1` common if GNOME login manager occupies `:0`
* `:20` virtual displays (ignore)

Use **ONLY the one tied to your real monitor session**.

---

# **4. Start x11vnc (Real Desktop Sharing)**

Use the detected display.

### If `echo $DISPLAY` = `:0`

```bash
x11vnc -display :0 -auth guess -forever -loop -noxdamage -repeat -rfbauth ~/.vnc/passwd -rfbport 5900
```

### If `echo $DISPLAY` = `:1`

```bash
x11vnc -display :1 -auth guess -forever -loop -noxdamage -repeat -rfbauth ~/.vnc/passwd -rfbport 5900
```

Leave this terminal open.
Your Ubuntu desktop is now shared over VNC.

---

# **5. Allow Port 5900 Through Firewall**

If UFW firewall is enabled:

```bash
sudo ufw allow 5900/tcp
```

---

# **6. Connect From Windows**

### *Do NOT use Windows Remote Desktop (RDP)*

Ubuntu's RDP creates **a new virtual session**, not the real desktop.

### Use a VNC client instead:

Recommended:

* **RealVNC Viewer** (best)
* TightVNC Viewer
* UltraVNC

Open your VNC viewer and connect to:

```
<your-ubuntu-IP>:5900
```

Example:

```
10.20.101.102:5900
```

Enter the VNC password you created.

You will now see the **same Ubuntu desktop that is on your monitor**, in real time.

---

# **7. (Optional) Start x11vnc Automatically at Boot**

Create a systemd service:

```bash
sudo nano /etc/systemd/system/x11vnc.service
```

Paste the following:

```
[Unit]
Description=Start x11vnc at startup
After=display-manager.service

[Service]
Type=simple
ExecStart=/usr/bin/x11vnc -display :0 -auth guess -forever -loop -noxdamage -repeat -rfbauth /home/molmed/.vnc/passwd -rfbport 5900

[Install]
WantedBy=multi-user.target
```

**Important:**
If your display is `:1`, change `-display :0` to `-display :1`.

---

### Save the file:

* Press **CTRL + O**, ENTER
* Press **CTRL + X**

---

### Reload systemd:

```bash
sudo systemctl daemon-reload
```

### Enable on boot:

```bash
sudo systemctl enable x11vnc
```

### Start now:

```bash
sudo systemctl start x11vnc
```

### Verify:

```bash
sudo systemctl status x11vnc
```

You should see:

```
Active: active (running)
```

---

# **Done!**

You now have a complete, stable, permanent connection method:

* Shows the **real physical desktop**
* Works after reboot
* Works when monitor is off
* Works without logging out

