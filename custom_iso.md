# Building a Custom Arch Linux ISO with JWM

A guide to creating a custom Arch Linux live ISO using [Archiso](https://wiki.archlinux.org/title/Archiso), featuring a lightweight Windows-style desktop powered by JWM.

The resulting ISO will include:
- JWM window manager
- Bottom taskbar
- Start menu
- Automatic desktop startup
- A dedicated live user
- Passwordless sudo
- Writable live-session overlay
- BIOS and UEFI boot support
- Ventoy compatibility

## Platform flags

Commands and instructions are marked according to where they should be executed.

| Flag | Meaning |
|---|---|
| `[GENERAL]` | Works on native Arch Linux and Arch Linux under WSL2 |
| `[WINDOWS]` | Run in Windows PowerShell or Windows settings |
| `[WSL]` | Run inside Arch Linux under WSL2 |
| `[LINUX]` | Run on a native Arch Linux installation |
| `[WARNING]` | Important limitations or potential problems |

**Important:** WSL2 is a best-effort build environment. Archiso is officially intended for Arch Linux, and WSL2 can encounter kernel, loop-device, or mount-namespace limitations. Native Arch Linux is the recommended build environment if WSL2 fails.

---

# Part 1 — Prepare the build environment

## Option A: Windows with WSL2

### 1. Install WSL2

[WINDOWS]

Open PowerShell as Administrator.

Install WSL:

```powershell
wsl --install
```

Restart Windows when prompted.

Update WSL:

```powershell
wsl --update
```

Set WSL2 as the default version:

```powershell
wsl --set-default-version 2
```

### 2. Install Arch Linux

[WINDOWS]

Install the official Arch Linux WSL distribution:

```powershell
wsl --install -d Arch
```

If that distribution name isn't available, check:

```powershell
wsl --list --online
```

Launch Arch Linux from the Start menu or run:

```powershell
wsl -d archlinux
```

Check the installed distribution:

```powershell
wsl -l -v
```

Make sure its version is `2`.

Reference: https://wiki.archlinux.org/title/Install_Arch_Linux_on_WSL

### 3. Prepare Arch Linux

[WSL]

Update the package databases and install Archiso:

```bash
sudo pacman -Syu --needed archiso
```

If the package signing keys need initialization:

```bash
sudo pacman-key --init
sudo pacman-key --populate archlinux
```

### 4. Check storage

[WSL]

Check available Linux filesystem space:

```bash
df -h /
```

Check Windows storage:

```powershell
Get-PSDrive C
```

Allow at least 25–30 GB of free space for the build.

[WARNING]

Keep the entire build environment inside the WSL Linux filesystem.

Use:

```text
/home/username/
```

Avoid:

```text
/mnt/c/
```

WSL's Windows-mounted filesystem does not provide the same Linux filesystem behavior needed for reliable ownership, permissions, and build operations.

---

## Option B: Native Arch Linux

### 1. Install Arch Linux

[LINUX]

If Arch Linux isn't installed yet:

1. Download the official Arch Linux ISO.
2. Write it to a USB drive using Ventoy or another USB imaging utility.
3. Boot the computer from the USB.
4. Connect to the internet.
5. Run:

```bash
archinstall
```

6. Complete the guided installation.
7. Reboot into your new Arch Linux installation.

Official download: https://archlinux.org/download/

Official installation guide: https://wiki.archlinux.org/title/Installation_guide

### 2. Install Archiso

[LINUX]

Update the system and install Archiso:

```bash
sudo pacman -Syu --needed archiso
```

You are now ready to follow the shared build instructions.

---

# Part 2 — Create the ISO profile

## 1. Create working directories

[GENERAL]

Create the profile, working directory, and output directory:

```bash
mkdir -p ~/custom-iso
mkdir -p ~/archiso-work
mkdir -p ~/out
```

## 2. Copy the official Archiso profile

[GENERAL]

Copy the official releng profile:

```bash
cp -r /usr/share/archiso/configs/releng/. ~/custom-iso/
```

Enter the profile:

```bash
cd ~/custom-iso
```

The releng profile is the same general foundation used to create the official Arch Linux installation medium.

Reference: https://github.com/archlinux/archiso

---

# Part 3 — Configure the desktop

## 1. Add desktop packages

[GENERAL]

Open the package list:

```bash
nano ~/custom-iso/packages.x86_64
```

Add:

```text
xorg-server
xorg-xinit
jwm
mesa
ttf-dejavu
xterm
sudo
```

Optional packages:

```text
pcmanfm
firefox
networkmanager
network-manager-applet
```

Save with `Ctrl+O`, Enter, and exit with `Ctrl+X`.

### Package descriptions

| Package | Purpose |
|---|---|
| xorg-server | Graphical display server |
| xorg-xinit | Starts Xorg using startx |
| jwm | Window manager, taskbar, and menu |
| mesa | Graphics support |
| ttf-dejavu | Fonts |
| xterm | Terminal |
| sudo | Administrative commands |
| pcmanfm | File manager (optional) |
| firefox | Web browser (optional) |

---

## 2. Configure writable live storage

[GENERAL]

The live ISO uses a read-only compressed filesystem with a writable overlay for changes made during the session.

We can configure the overlay using:

```text
cow_spacesize=25%
```

Open the profile configuration:

```bash
nano ~/custom-iso/profiledef.sh
```

Find the architecture-specific kernel parameter variable or add the following assignment:

```bash
kernel_params_x86_64="${kernel_params_x86_64:+$kernel_params_x86_64 }cow_spacesize=25%"
```

Save the file.

[WARNING]

Do not add a second conflicting assignment if you already have custom kernel parameters. Preserve the existing parameters and append `cow_spacesize=25%`.

The percentage configures the overlay size relative to available memory; it does not mean that this amount of RAM is permanently reserved at startup.

---

# Part 4 — Configure the live user

We will create a regular user called `liveuser`.

The user will have:
- Automatic login on TTY1
- Automatic graphical startup
- Passwordless sudo

For this temporary live environment, the account will not require an interactive password.

## 1. Create a systemd-sysusers configuration

[GENERAL]

Create the configuration directory:

```bash
mkdir -p ~/custom-iso/airootfs/etc/sysusers.d
```

Create the user definition:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/etc/sysusers.d/liveuser.conf
u liveuser 1000 "Live User" /home/liveuser /usr/bin/bash
EOF
```

This creates the user and its primary group when the live system initializes.

## 2. Create the home directory

[GENERAL]

Create the home directory:

```bash
mkdir -p ~/custom-iso/airootfs/home/liveuser
```

Create a tmpfiles configuration:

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

Create the sudoers directory:

```bash
mkdir -p ~/custom-iso/airootfs/etc/sudoers.d
```

Create the configuration:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/etc/sudoers.d/liveuser
liveuser ALL=(ALL:ALL) NOPASSWD: ALL
EOF
```

This allows the live user to execute administrative commands without entering a password.

---

# Part 5 — Configure automatic desktop startup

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

This makes TTY1 automatically log in as `liveuser`.

## 2. Configure Bash startup

[GENERAL]

Create `.bash_profile`:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/home/liveuser/.bash_profile
if [ -z "$DISPLAY" ] && [ "$XDG_VTNR" = 1 ]; then
    exec startx
fi
EOF
```

This automatically starts Xorg when the user logs into TTY1.

## 3. Configure Xorg startup

[GENERAL]

Create `.xinitrc`:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/home/liveuser/.xinitrc
exec jwm
EOF
```

This launches JWM when Xorg starts.

## 4. Configure JWM

[GENERAL]

Create the JWM configuration:

```bash
cat << 'EOF' > ~/custom-iso/airootfs/home/liveuser/.jwmrc
<?xml version="1.0"?>
<JWM>
    <RootMenu onroot="123">
        <Program label="Terminal">xterm</Program>
        <Separator/>
        <Restart label="Restart JWM"/>
        <Exit label="Exit" confirm="true"/>
        <Program label="Reboot">sudo systemctl reboot</Program>
        <Program label="Shutdown">sudo systemctl poweroff</Program>
    </RootMenu>

    <Tray x="0" y="-1" height="28" autohide="off">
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

The desktop includes:
- Start button
- Application menu
- Window task list
- System clock
- Dark background

Additional applications can be added inside `RootMenu`.

For example:

```xml
<Program label="File Manager">pcmanfm</Program>
<Program label="Firefox">firefox</Program>
```

These entries require their corresponding packages to be included in `packages.x86_64`.

---

# Part 6 — Configure file permissions

[GENERAL]

Archiso does not preserve the original ownership and permissions of files copied from the `airootfs` overlay.

We must explicitly configure them in `profiledef.sh`.

Open:

```bash
nano ~/custom-iso/profiledef.sh
```

Find the existing:

```bash
file_permissions=(
```

Add the following entries inside the existing array:

```bash
["/etc/sudoers.d/liveuser"]="0:0:0440"
["/home/liveuser"]="1000:1000:0750"
["/home/liveuser/.bash_profile"]="1000:1000:0644"
["/home/liveuser/.xinitrc"]="1000:1000:0644"
["/home/liveuser/.jwmrc"]="1000:1000:0644"
```

Do not create another `file_permissions` array.

The `sysusers.d` configuration handles account creation, so manually modifying `/etc/passwd` and `/etc/shadow` is unnecessary.

Reference: https://github.com/archlinux/archiso/blob/master/docs/README.profile.rst

---

# Part 7 — Build the ISO

## 1. Verify the profile

[GENERAL]

Check that your profile exists:

```bash
ls ~/custom-iso
```

Check the package list:

```bash
cat ~/custom-iso/packages.x86_64
```

Check your profile configuration:

```bash
grep -n 'kernel_params_x86_64\|file_permissions' ~/custom-iso/profiledef.sh
```

## 2. Run mkarchiso

[GENERAL]

Start the build:

```bash
sudo mkarchiso -v \
    -w ~/archiso-work \
    -o ~/out \
    ~/custom-iso
```

Archiso will:
1. Prepare the build environment.
2. Download required packages.
3. Install the packages into the image filesystem.
4. Apply the custom filesystem overlay.
5. Configure ownership and permissions.
6. Generate the compressed live filesystem.
7. Generate the bootable ISO.

This can take several minutes or longer depending on hardware and internet speed.

[WARNING]

Keep at least 25–30 GB of free storage available during the build.

If `/tmp` is mounted in RAM, avoid using it for the build workspace.

The command above deliberately uses a workspace inside your Linux home directory.

## 3. Verify the generated ISO

[GENERAL]

Check the output directory:

```bash
ls -lh ~/out/
```

You should see an ISO file.

You can also calculate its checksum:

```bash
sha256sum ~/out/*.iso
```

---

# Part 8 — Test the ISO

Testing before writing the ISO to Ventoy is recommended.

## Option A: QEMU

[LINUX]

Install QEMU and UEFI firmware:

```bash
sudo pacman -S --needed qemu-desktop edk2-ovmf
```

Archiso provides a helper script called `run_archiso`.

Check its available options:

```bash
run_archiso -h
```

Boot the ISO using UEFI:

```bash
run_archiso -i ~/out/YOUR_ISO.iso
```

Replace `YOUR_ISO.iso` with the actual filename.

For BIOS testing:

```bash
run_archiso -b -i ~/out/YOUR_ISO.iso
```

[WSL]

QEMU may also work under WSLg, but graphical virtualization and device support can vary. Native Linux is recommended for reliable testing.

## What to test

- Does the ISO boot?
- Does automatic login work?
- Does JWM start?
- Does the Start menu open?
- Does the terminal open?
- Does the taskbar display running applications?
- Does sudo work?
- Do reboot and shutdown work?
- Does the desktop work with your graphics hardware?

---

# Part 9 — Copy to Ventoy

## Option A: Windows

[WSL]

Copy the finished ISO into Windows Downloads.

Replace `WINDOWS_USERNAME` with your actual Windows account folder:

```bash
cp ~/out/*.iso /mnt/c/Users/WINDOWS_USERNAME/Downloads/
```

Then:
1. Open File Explorer.
2. Navigate to Downloads.
3. Copy the ISO.
4. Open the Ventoy USB data partition.
5. Paste the ISO into the USB drive.

## Option B: Native Linux

[LINUX]

Identify your USB device:

```bash
lsblk
```

Mount the Ventoy data partition:

```bash
sudo mkdir -p /mnt/ventoy
sudo mount /dev/sdX1 /mnt/ventoy
```

Replace `/dev/sdX1` with the actual Ventoy data partition.

Copy the ISO:

```bash
sudo cp ~/out/*.iso /mnt/ventoy/
```

Sync the filesystem:

```bash
sync
```

Unmount the USB:

```bash
sudo umount /mnt/ventoy
```

[WARNING]

Double-check the USB partition before mounting or copying. Never assume that the USB device is `/dev/sda`.

---

# Part 10 — Boot the custom ISO

1. Insert the Ventoy USB.
2. Boot the target computer from USB.
3. Select Ventoy.
4. Select your custom Arch ISO.
5. Choose normal boot mode.
6. Wait for Arch Linux to initialize.

If everything works, the system should automatically log into `liveuser` and launch JWM.

You should see your Windows-style desktop without needing to manually log in or execute `startx`.

---

# Troubleshooting

| Problem | Possible solution |
|---|---|
| `mkarchiso` cannot mount filesystems | Try native Arch Linux instead of WSL2 |
| Loop-device errors in WSL | Check WSL2 kernel/device support |
| Package not found | Update with `sudo pacman -Syu` |
| JWM doesn't start | Check `.xinitrc`, Xorg, and package installation |
| Automatic login fails | Check the getty override |
| Permission errors | Verify `file_permissions` |
| Sudo doesn't work | Check sudoers syntax and file permissions |
| ISO doesn't boot | Check BIOS/UEFI boot configuration |
| Desktop appears blank | Check JWM configuration and Xorg logs |

To inspect Xorg logs:

```bash
cat ~/.local/share/xorg/Xorg.0.log
```

To inspect JWM startup errors, launch it from a terminal:

```bash
jwm
```

---

# Useful maintenance commands

## Clean the build workspace

[GENERAL]

After successfully building the ISO:

```bash
sudo rm -rf ~/archiso-work
```

This removes temporary build files. Keep your `custom-iso` profile and `out` directory.

## Rebuild the ISO

[GENERAL]

After changing the profile or package list:

```bash
sudo mkarchiso -v \
    -w ~/archiso-work \
    -o ~/out \
    ~/custom-iso
```

If you encounter stale build artifacts, remove the workspace and rebuild:

```bash
sudo rm -rf ~/archiso-work
mkdir -p ~/archiso-work
```

Then rerun `mkarchiso`.

---

# References

- [Archiso GitHub Repository](https://github.com/archlinux/archiso)
- [Archiso Profile Documentation](https://github.com/archlinux/archiso/blob/master/docs/README.profile.rst)
- [Archiso Manual](https://man.archlinux.org/man/mkarchiso.1)
- [Arch Linux Installation Guide](https://wiki.archlinux.org/title/Installation_guide)
- [Arch Linux on WSL](https://wiki.archlinux.org/title/Install_Arch_Linux_on_WSL)
- [Microsoft WSL Installation Guide](https://learn.microsoft.com/windows/wsl/install)
- [JWM Official Website](https://joewing.net/projects/jwm/)

---

# Future Improvements

Potential additions for future ISO versions:

- [ ] PCManFM file manager
- [ ] Firefox browser
- [ ] NetworkManager with graphical Wi-Fi controls
- [ ] Custom wallpaper
- [ ] Custom JWM theme
- [ ] Better graphics-driver support
- [ ] Tailscale integration
- [ ] Sunshine/Moonlight integration
- [ ] Stream OS branding
- [ ] Automated first-boot configuration
- [ ] QEMU testing automation
- [ ] Automated ISO versioning and release generation

**End of guide.**
