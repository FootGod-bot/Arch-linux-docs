# Building a Custom Arch Linux ISO with JWM

Build a lightweight, Windows-style Arch Linux live ISO using Archiso and JWM, with desktop icons, file-manager integration, and full clipboard support.

## Included features

- JWM desktop environment
- Windows-style Start menu
- Bottom taskbar
- Application window list
- System clock
- Firefox web browser
- PCManFM file manager
- Traditional desktop icons linked to `~/Desktop`
- Desktop wallpaper and preferences
- XTerm terminal
- NetworkManager system tray applet
- Parcellite clipboard manager
- Clipboard history
- Standard graphical copy/paste
- XTerm copy/paste keyboard shortcuts
- Automatic login
- Automatic desktop startup
- Writable live-session overlay
- BIOS and UEFI boot support
- Ventoy compatibility

## Platform flags

| Flag | Meaning |
|---|---|
| `[GENERAL]` | Native Arch Linux and Arch Linux under WSL2 |
| `[WINDOWS]` | Windows PowerShell or Windows settings |
| `[WSL]` | Arch Linux running under WSL2 |
| `[LINUX]` | Native Arch Linux |
| `[WARNING]` | Important limitations or potential problems |

**Note:** WSL2 is a best-effort build environment. Native Arch Linux is recommended if WSL2 encounters mount or loop-device problems.

---

# Part 1 — Prepare the build environment

## Option A: Windows with WSL2

### 1. Install WSL2

[WINDOWS]

Open PowerShell as Administrator:

```powershell
wsl --install
```

Restart Windows if prompted.

Update WSL:

```powershell
wsl --update
```

Set WSL2 as the default:

```powershell
wsl --set-default-version 2
```

### 2. Install Arch Linux

[WINDOWS]

```powershell
wsl --install -d Arch
```

If the distribution isn't available:

```powershell
wsl --list --online
```

Verify the installation:

```powershell
wsl -l -v
```

Make sure Arch is running version 2.

### 3. Prepare Arch

[WSL]

```bash
sudo pacman -Syu --needed archiso
```

If package signing keys need initialization:

```bash
sudo pacman-key --init
sudo pacman-key --populate archlinux
```

### 4. Check available storage

[WSL]

```bash
df -h /
```

[WINDOWS]

```powershell
Get-PSDrive C
```

Allow at least 25–30 GB of free storage.

[WARNING]

Keep your build files inside the Linux filesystem, such as `/home/username/`. Avoid `/mnt/c/` for the build itself.

---

## Option B: Native Arch Linux

### 1. Install Arch Linux

[LINUX]

If Arch isn't installed:

1. Download the official Arch Linux ISO.
2. Boot from USB.
3. Connect to the internet.
4. Run `archinstall`.
5. Complete the installation.
6. Reboot.

Download: https://archlinux.org/download/

### 2. Install Archiso

[LINUX]

```bash
sudo pacman -Syu --needed archiso
```

---

# Part 2 — Create the ISO profile

[GENERAL]

Create the working directories:

```bash
mkdir -p ~/custom-iso
mkdir -p ~/archiso-work
mkdir -p ~/out
```

Copy the official releng profile:

```bash
cp -r /usr/share/archiso/configs/releng/. ~/custom-iso/
```

Enter the profile:

```bash
cd ~/custom-iso
```

---

# Part 3 — Install desktop packages

[GENERAL]

Open the package list:

```bash
nano ~/custom-iso/packages.x86_64
```

Add the following packages:

```text
xorg-server
xorg-xinit
xorg-xrdb
jwm
mesa
ttf-dejavu
xterm
pcmanfm
firefox
network-manager-applet
networkmanager
parcellite
sudo
```

### Package descriptions

| Package | Purpose |
|---|---|
| xorg-server | X11 display server |
| xorg-xinit | Starts Xorg |
| xorg-xrdb | Loads X11 resource configurations |
| jwm | Window manager, taskbar, and Start menu |
| mesa | Graphics support |
| ttf-dejavu | Fonts |
| xterm | Terminal |
| pcmanfm | File manager and desktop manager |
| firefox | Web browser |
| network-manager-applet | Graphical network tray applet |
| networkmanager | Network connection management |
| parcellite | Clipboard manager and history |
| sudo | Administrative commands |

Save with `Ctrl+O`, Enter, and exit with `Ctrl+X`.

---

# Part 4 — Configure the live environment

## 1. Configure writable storage

[GENERAL]

Open:

```bash
nano ~/custom-iso/profiledef.sh
```

Append `cow_spacesize=25%` to the existing x86_64 kernel parameters, preserving any existing parameters.

For example, if the variable is empty:

```bash
kernel_params_x86_64="cow_spacesize=25%"
```

Do not overwrite existing kernel parameters.

## 2. Create the live user

[GENERAL]

Create the systemd-sysusers directory:

```bash
mkdir -p ~/custom-iso/airootfs/etc/sysusers.d
```

Create the user definition:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/etc/sysusers.d/liveuser.conf
u liveuser 1000 "Live User" /home/liveuser /usr/bin/bash
EOF
```

Create the home directory:

```bash
mkdir -p ~/custom-iso/airootfs/home/liveuser
```

Create its tmpfiles configuration:

```bash
mkdir -p ~/custom-iso/airootfs/etc/tmpfiles.d
```

```bash
cat << 'EOF' > ~/custom-iso/airootfs/etc/tmpfiles.d/liveuser.conf
d /home/liveuser 0750 liveuser liveuser -
EOF
```

## 3. Create the desktop folder

[GENERAL]

Create the desktop directory:

```bash
mkdir -p ~/custom-iso/airootfs/home/liveuser/Desktop
```

Configure the XDG desktop directory:

```bash
mkdir -p ~/custom-iso/airootfs/home/liveuser/.config
```

```bash
cat << 'EOF' > ~/custom-iso/airootfs/home/liveuser/.config/user-dirs.dirs
XDG_DESKTOP_DIR="$HOME/Desktop"
EOF
```

This makes PCManFM use the live user's `~/Desktop` folder for desktop icons.

## 4. Configure passwordless sudo

[GENERAL]

```bash
mkdir -p ~/custom-iso/airootfs/etc/sudoers.d
```

```bash
cat << 'EOF' > ~/custom-iso/airootfs/etc/sudoers.d/liveuser
liveuser ALL=(ALL:ALL) NOPASSWD: ALL
EOF
```

---

# Part 5 — Configure automatic startup

## 1. Enable automatic login

[GENERAL]

Create the systemd override directory:

```bash
mkdir -p ~/custom-iso/airootfs/etc/systemd/system/getty@tty1.service.d
```

Create the configuration:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/etc/systemd/system/getty@tty1.service.d/autologin.conf
[Service]
ExecStart=
ExecStart=-/sbin/agetty -o '-p -f -- \u' --noclear --autologin liveuser %I $TERM
EOF
```

## 2. Configure automatic graphical startup

[GENERAL]

Create `.bash_profile`:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/home/liveuser/.bash_profile
if [ -z "$DISPLAY" ] && [ "$XDG_VTNR" = 1 ]; then
    exec startx
fi
EOF
```

## 3. Configure `.xinitrc`

[GENERAL]

Create:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/home/liveuser/.xinitrc
# Load X11 application resources.
xrdb -merge ~/.Xresources

# Start clipboard manager.
parcellite &

# Start NetworkManager applet.
nm-applet &

# Start PCManFM desktop manager.
pcmanfm --desktop &

# Start JWM.
exec jwm
EOF
```

**Important: PCManFM must run in the background.**

The `&` is required. Without it, PCManFM will block the rest of the startup script.

Starting PCManFM with `--desktop`:

- Draws desktop icons.
- Uses `~/Desktop` as the desktop folder.
- Provides desktop wallpaper management.
- Allows desktop preferences to be opened.
- Runs alongside JWM without replacing the window manager.

The desktop manager must be running before opening its preferences.

## 4. Enable NetworkManager

[GENERAL]

Create the systemd preset directory:

```bash
mkdir -p ~/custom-iso/airootfs/etc/systemd/system-preset
```

Create a preset file:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/etc/systemd/system-preset/50-networkmanager.preset
enable NetworkManager.service
EOF
```

This enables NetworkManager when systemd processes its presets during the live system startup.

The tray applet is started through `.xinitrc`.

---

# Part 6 — Configure clipboard support

## 1. Create the X11 resource configuration

[GENERAL]

Create:

```bash
nano ~/custom-iso/airootfs/home/liveuser/.Xresources
```

Add:

```text
! Enable XTerm selection to use the standard clipboard.
XTerm*selectToClipboard: true

! Configure familiar copy and paste shortcuts.
XTerm*VT100.Translations: #override \
    Ctrl Shift <KeyPress> C: copy-selection(CLIPBOARD) \n\
    Ctrl Shift <KeyPress> V: insert-selection(CLIPBOARD)
```

This configures XTerm to use the standard CLIPBOARD selection.

## 2. Configure Parcellite

Parcellite automatically starts through `.xinitrc`.

Its responsibilities include:

- Keeping clipboard history.
- Preserving copied text when the original application closes.
- Allowing previously copied text to be retrieved.
- Providing a clipboard history interface.

You can configure its history size, keyboard shortcuts, and other preferences through its graphical preferences interface.

**Note:** Parcellite provides clipboard history. It is not required for ordinary Ctrl+C / Ctrl+V between Firefox and PCManFM.

## 3. Clipboard shortcuts

| Application | Copy | Paste |
|---|---|---|
| Firefox | Ctrl+C | Ctrl+V |
| PCManFM | Ctrl+C | Ctrl+V |
| XTerm | Ctrl+Shift+C | Ctrl+Shift+V |
| Other GTK applications | Ctrl+C | Ctrl+V |

For XTerm, selecting text with your mouse also copies it to the standard clipboard.

---

# Part 7 — Configure JWM

## 1. Create the JWM configuration

[GENERAL]

```bash
cat << 'EOF' > ~/custom-iso/airootfs/home/liveuser/.jwmrc
<?xml version="1.0"?>
<JWM>

    <RootMenu onroot="123">
        <Program label="Firefox">firefox</Program>
        <Program label="File Manager">pcmanfm</Program>
        <Program label="Terminal">xterm</Program>

        <Separator/>

        <Program label="Network Manager">nm-connection-editor</Program>

        <Separator/>

        <Restart label="Restart JWM"/>
        <Exit label="Exit" confirm="true"/>
        <Program label="Reboot">systemctl reboot</Program>
        <Program label="Shutdown">systemctl poweroff</Program>
    </RootMenu>

    <Tray x="0" y="-1" height="30" autohide="off">

        <TrayButton label="Start">root:1</TrayButton>

        <TaskList maxwidth="200"/>

        <Dock/>

        <Clock format="%H:%M"/>

    </Tray>

    <Desktops width="1" height="1">
        <Background type="solid">#1e242b</Background>
    </Desktops>

</JWM>
EOF
```

### Start menu layout

| Menu entry | Command |
|---|---|
| Firefox | `firefox` |
| File Manager | `pcmanfm` |
| Terminal | `xterm` |
| Network Manager | `nm-connection-editor` |
| Restart JWM | Built-in JWM action |
| Exit | Built-in JWM action |
| Reboot | `systemctl reboot` |
| Shutdown | `systemctl poweroff` |

The bottom taskbar contains:

- Start button
- Running application list
- NetworkManager applet
- Clock

## 2. Configure the JWM tray

The `<Dock/>` element provides the system tray for applications such as NetworkManager.

The NetworkManager applet is launched through `.xinitrc`:

```bash
nm-applet &
```

**Do not use a `<Swallow>` block for `nm-applet`.** The native JWM dock handles its system tray icon.

## 3. Configure PCManFM desktop preferences

[GENERAL]

PCManFM needs to be running before its desktop preferences can be opened.

During a live session, run:

```bash
mkdir -p ~/Desktop
pcmanfm --desktop &
```

Then open:

```bash
pcmanfm --desktop-pref
```

Configure:

- Desktop wallpaper.
- Desktop icon visibility.
- Icon size.
- Desktop appearance.
- Right-click menu behavior.

**Important:** The desktop manager must remain running in the background. If you open desktop preferences before starting it, PCManFM may report:

`Desktop manager is not active`

The background command fixes this.

### Right-click menu

When using PCManFM as the desktop manager, its right-click menu may replace the JWM root menu.

In PCManFM desktop preferences, enable:

**Show menus provided by window managers when desktop is clicked.**

This allows JWM's root menu to remain accessible.

### Wallpaper

Once PCManFM controls the desktop surface, configure the wallpaper through PCManFM's desktop preferences rather than relying on JWM's `<Background>` setting.

---

# Part 8 — Set file permissions

[GENERAL]

Open:

```bash
nano ~/custom-iso/profiledef.sh
```

Find the existing `file_permissions` array.

Add these entries:

```bash
["/etc/sudoers.d/liveuser"]="0:0:0440"
["/home/liveuser"]="1000:1000:0750"
["/home/liveuser/Desktop"]="1000:1000:0755"
["/home/liveuser/.config"]="1000:1000:0755"
["/home/liveuser/.config/user-dirs.dirs"]="1000:1000:0644"
["/home/liveuser/.bash_profile"]="1000:1000:0644"
["/home/liveuser/.xinitrc"]="1000:1000:0644"
["/home/liveuser/.jwmrc"]="1000:1000:0644"
["/home/liveuser/.Xresources"]="1000:1000:0644"
```

Add them inside the existing array. Do not create a second array.

---

# Part 9 — Build the ISO

## 1. Verify the profile

[GENERAL]

```bash
ls ~/custom-iso
```

Check the packages:

```bash
cat ~/custom-iso/packages.x86_64
```

Check the clipboard configuration:

```bash
cat ~/custom-iso/airootfs/home/liveuser/.Xresources
```

Check the startup configuration:

```bash
cat ~/custom-iso/airootfs/home/liveuser/.xinitrc
```

Check the desktop configuration:

```bash
cat ~/custom-iso/airootfs/home/liveuser/.config/user-dirs.dirs
```

Check the JWM configuration:

```bash
cat ~/custom-iso/airootfs/home/liveuser/.jwmrc
```

## 2. Build

[GENERAL]

```bash
sudo mkarchiso -v \
    -w ~/archiso-work \
    -o ~/out \
    ~/custom-iso
```

Wait for the build to finish.

## 3. Verify the ISO

[GENERAL]

```bash
ls -lh ~/out/
```

Calculate the checksum:

```bash
sha256sum ~/out/*.iso
```

---

# Part 10 — Test the ISO

## QEMU testing

[LINUX]

Install QEMU:

```bash
sudo pacman -S --needed qemu-desktop edk2-ovmf
```

Check the Archiso helper:

```bash
run_archiso -h
```

Launch the ISO:

```bash
run_archiso -i ~/out/YOUR_ISO.iso
```

Replace `YOUR_ISO.iso` with the generated filename.

[WSL]

QEMU may work through WSLg, but hardware acceleration and display integration can vary. Native Linux is recommended for reliable testing.

## Testing checklist

- [ ] ISO boots successfully.
- [ ] Automatic login works.
- [ ] JWM launches.
- [ ] Start menu opens.
- [ ] Firefox launches.
- [ ] PCManFM launches.
- [ ] Desktop icons appear.
- [ ] Desktop icons link to `~/Desktop`.
- [ ] Desktop wallpaper preferences open.
- [ ] Desktop right-click menu works.
- [ ] XTerm launches.
- [ ] NetworkManager starts.
- [ ] NetworkManager applet appears.
- [ ] Network connection controls work.
- [ ] Reboot works.
- [ ] Shutdown works.

### Clipboard testing checklist

- [ ] Copy text in Firefox using Ctrl+C.
- [ ] Paste text in Firefox using Ctrl+V.
- [ ] Copy text from Firefox and paste into PCManFM's filename field.
- [ ] Copy text from PCManFM and paste into Firefox.
- [ ] Copy text from XTerm using Ctrl+Shift+C.
- [ ] Paste text into XTerm using Ctrl+Shift+V.
- [ ] Copy text and close its original application.
- [ ] Verify the copied text remains available through Parcellite.
- [ ] Verify clipboard history can retrieve previous entries.

---

# Part 11 — Copy to Ventoy

## Windows / WSL

[WSL]

Copy the ISO to Windows Downloads:

```bash
cp ~/out/*.iso /mnt/c/Users/WINDOWS_USERNAME/Downloads/
```

Replace `WINDOWS_USERNAME` with your Windows account folder.

Open File Explorer and copy the ISO onto the Ventoy data partition.

## Native Linux

[LINUX]

Identify the USB:

```bash
lsblk
```

Mount the Ventoy data partition:

```bash
sudo mkdir -p /mnt/ventoy
sudo mount /dev/sdX1 /mnt/ventoy
```

Replace `/dev/sdX1` with the correct partition.

Copy:

```bash
sudo cp ~/out/*.iso /mnt/ventoy/
sync
```

Unmount:

```bash
sudo umount /mnt/ventoy
```

---

# Troubleshooting

| Problem | Possible solution |
|---|---|
| ISO build fails | Inspect the first actual error |
| WSL mount failure | Try native Arch Linux, even if it's in a VM |
| JWM doesn't launch | Check `.xinitrc` and Xorg |
| Firefox doesn't launch | Check package installation and logs |
| PCManFM doesn't launch | Check package installation |
| Desktop icons don't appear | Check `pcmanfm --desktop` and `~/Desktop` |
| Desktop manager is not active | Run `pcmanfm --desktop &` before opening preferences |
| Desktop preferences won't open | Make sure PCManFM's desktop manager is running |
| Wallpaper doesn't change | Use `pcmanfm --desktop-pref` |
| Desktop right-click menu is missing | Enable the window-manager menu option in PCManFM preferences |
| No network icon | Check NetworkManager and `nm-applet` |
| NetworkManager doesn't start | Check systemd service activation |
| Start menu doesn't open | Check `.jwmrc` XML syntax |
| Permission errors | Verify `profiledef.sh` |
| ISO doesn't boot | Check BIOS/UEFI boot settings |
| Clipboard doesn't work | Check X11 and application clipboard support |
| XTerm copy doesn't work | Check `.Xresources` and `xrdb` |
| Parcellite doesn't start | Run `parcellite` manually and inspect errors |
| Clipboard history disappears | Check Parcellite is running |
| XTerm shortcuts don't work | Check XTerm translation resource syntax |

---

# References

- https://github.com/archlinux/archiso
- https://wiki.archlinux.org/title/Archiso
- https://wiki.archlinux.org/title/NetworkManager
- https://wiki.archlinux.org/title/Clipboard
- https://wiki.archlinux.org/title/Xterm
- https://archlinux.org/packages/extra/x86_64/parcellite/
- https://joewing.net/projects/jwm/
- https://learn.microsoft.com/windows/wsl/

**End of guide.**
