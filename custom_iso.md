# Building a Custom Arch Linux ISO with JWM

Build a lightweight, Windows-style Arch Linux live ISO using Archiso and JWM.

## Included features

- JWM desktop environment
- Windows-style Start menu
- Bottom taskbar
- Application window list
- System clock
- Firefox web browser
- PCManFM file manager
- XTerm terminal
- NetworkManager system tray applet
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
jwm
mesa
ttf-dejavu
xterm
pcmanfm
firefox
network-manager-applet
networkmanager
sudo
```

### Package descriptions

| Package | Purpose |
|---|---|
| xorg-server | X11 display server |
| xorg-xinit | Starts Xorg |
| jwm | Window manager, taskbar, and Start menu |
| mesa | Graphics support |
| ttf-dejavu | Fonts |
| xterm | Terminal |
| pcmanfm | File manager |
| firefox | Web browser |
| network-manager-applet | Graphical network tray applet |
| networkmanager | Network connection management |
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

## 3. Configure passwordless sudo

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

Create `.xinitrc`:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/home/liveuser/.xinitrc
exec jwm
EOF
```

## 3. Enable NetworkManager

[GENERAL]

Create the systemd preset directory:

```bash
mkdir -p ~/custom-iso/airootfs/etc/systemd/system
```

Create a preset file:

```bash
mkdir -p ~/custom-iso/airootfs/etc/systemd/system-preset
```

```bash
cat << 'EOF' > ~/custom-iso/airootfs/etc/systemd/system-preset/50-networkmanager.preset
enable NetworkManager.service
EOF
```

This enables NetworkManager when systemd processes its presets during the live system startup.

The tray applet will be started by the desktop session in the next step.

---

# Part 6 — Configure JWM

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
        <Program label="Reboot">sudo systemctl reboot</Program>
        <Program label="Shutdown">sudo systemctl poweroff</Program>
    </RootMenu>

    <Tray x="0" y="-1" height="30" autohide="off">

        <TrayButton label="Start">root:1</TrayButton>

        <TaskList maxwidth="200"/>

        <Dock/>

        <Swallow name="nm-applet" width="24">
            nm-applet
        </Swallow>

        <Clock format="%H:%M"/>

    </Tray>

    <Desktops width="1" height="1">
        <Background type="solid">#1e242b</Background>
    </Desktops>

</JWM>
EOF
```

### Start menu layout

The menu will contain:

| Menu entry | Command |
|---|---|
| Firefox | `firefox` |
| File Manager | `pcmanfm` |
| Terminal | `xterm` |
| Network Manager | `nm-connection-editor` |
| Restart JWM | Built-in JWM action |
| Exit | Built-in JWM action |
| Reboot | `sudo systemctl reboot` |
| Shutdown | `sudo systemctl poweroff` |

The bottom taskbar contains:
- Start button
- Running application list
- NetworkManager applet
- Clock

## 2. Start the network applet

[GENERAL]

Update `.xinitrc`:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/home/liveuser/.xinitrc
nm-applet &
exec jwm
EOF
```

This launches the NetworkManager tray applet alongside JWM.

---

# Part 7 — Set file permissions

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
["/home/liveuser/.bash_profile"]="1000:1000:0644"
["/home/liveuser/.xinitrc"]="1000:1000:0644"
["/home/liveuser/.jwmrc"]="1000:1000:0644"
```

Add them inside the existing array. Do not create a second array.

---

# Part 8 — Build the ISO

## 1. Verify the profile

[GENERAL]

```bash
ls ~/custom-iso
```

Check the packages:

```bash
cat ~/custom-iso/packages.x86_64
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

# Part 9 — Test the ISO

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
- [ ] XTerm launches.
- [ ] NetworkManager starts.
- [ ] NetworkManager applet appears.
- [ ] Network connection controls work.
- [ ] Reboot works.
- [ ] Shutdown works.

---

# Part 10 — Copy to Ventoy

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
| WSL mount failure | Try native Arch Linux |
| JWM doesn't launch | Check `.xinitrc` and Xorg |
| Firefox doesn't launch | Check package installation and logs |
| PCManFM doesn't launch | Check package installation |
| No network icon | Check NetworkManager and `nm-applet` |
| NetworkManager doesn't start | Check systemd service activation |
| Start menu doesn't open | Check `.jwmrc` XML syntax |
| Permission errors | Verify `profiledef.sh` |
| ISO doesn't boot | Check BIOS/UEFI boot settings |

---

# Future Improvements

- [ ] Custom wallpaper
- [ ] Custom JWM theme
- [ ] Stream OS branding
- [ ] Tailscale integration
- [ ] Sunshine/Moonlight integration
- [ ] Additional system utilities
- [ ] Automated ISO versioning
- [ ] Automated build script
- [ ] First-boot setup wizard

---

# References

- https://github.com/archlinux/archiso
- https://wiki.archlinux.org/title/Archiso
- https://wiki.archlinux.org/title/NetworkManager
- https://joewing.net/projects/jwm/
- https://learn.microsoft.com/windows/wsl/

**End of guide.**
