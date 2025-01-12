I would advise setting up git and cloning the repo somewhere on your computer, preferably accessible by all users if that's needed. I would recommend using VScode and installing Python via the installer if you're on a Windows system, or your distro's python if on Linux. you can use VScode to run and test the webserver and your edits.

Once your edits are made for your setup and display, you need to compile it and set it up for autostart on your system.

For Windows, you need to put the executable in `C:\Users\(your user)\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup` to start the Flask server. It'll likely flag it when you first run it, but let it run and it shouldn't do it again. It might also be a good idea to [disable the Windows startup delay](https://www.howtogeek.com/403162/how-to-disable-the-windows-10-startup-delay/), but only if your computer is sufficiently powerful for everything you have

For Linux, it really depends. My advice, if you're using a distro that uses systemd, would be to run the script from a system-wide systemd service
```
[Unit]
Description=OSM startup for Linux
After=multi-user.target

[Service]
ExecStart=/path/to/OSM
Type=simple

[Install]
WantedBy=multi-user.target
```
save the file with the file extension `.service` and put it in `/etc/systemd/system/`
reload the systemd daemon: `sudo systemctl daemon-reload`
and then enable the service: `sudo systemctl enable OSM.service`

the web server should now start on boot

as far as making the executable, pyinstaller can do this for both Windows and Linux: `pyinstaller -D -F -n OSM -c "app.py"`