# 09 — Package Management

## Theory

### What is a Package Manager?
A package manager handles:
- Download from repositories
- Dependency resolution
- Installation, upgrade, removal
- Integrity verification (checksums/signatures)

### Package Formats by Distro
| Format | Extension | Distros |
|--------|-----------|---------|
| DEB | `.deb` | Debian, Ubuntu, Mint |
| RPM | `.rpm` | RHEL, CentOS, Fedora, SUSE |
| Pacman | `.pkg.tar.xz` | Arch Linux, Manjaro |
| Snap | `.snap` | Ubuntu (cross-distro) |
| Flatpak | `.flatpak` | Cross-distro |
| AppImage | `.AppImage` | Cross-distro (no install needed) |

---

## APT — Debian/Ubuntu

### Package Operations
```bash
# Update package index (ALWAYS do this before install)
sudo apt update

# Upgrade installed packages
sudo apt upgrade                        # upgrade packages
sudo apt full-upgrade                   # upgrade + remove if needed
sudo apt dist-upgrade                   # same as full-upgrade

# Install packages
sudo apt install nginx                  # install
sudo apt install nginx=1.18.0          # specific version
sudo apt install -y nginx              # no confirmation prompt
sudo apt install ./local.deb           # install local .deb file
sudo apt install --reinstall nginx     # reinstall

# Remove packages
sudo apt remove nginx                  # remove package (keep config)
sudo apt purge nginx                   # remove package + config files
sudo apt autoremove                    # remove unused dependencies
sudo apt clean                         # remove cached .deb files
sudo apt autoclean                     # remove outdated cached .debs

# Search and info
apt search nginx                        # search by name/description
apt show nginx                          # package metadata
apt list --installed                   # all installed packages
apt list --installed | grep nginx      # check if specific package installed
apt list --upgradable                  # packages with upgrades available
apt-cache policy nginx                 # version + repo info
apt-cache depends nginx                # dependencies
apt-cache rdepends nginx               # reverse dependencies (who needs it)
```

### dpkg — Low-Level DEB Tool
```bash
dpkg -l                                # list all installed packages
dpkg -l | grep nginx
dpkg -s nginx                          # package status/info
dpkg -L nginx                          # list files installed by package
dpkg -S /usr/sbin/nginx               # which package owns a file
dpkg -i package.deb                   # install local .deb
dpkg -r nginx                          # remove package
dpkg -P nginx                          # purge package
dpkg --get-selections                  # list all installed with status
dpkg-query -W -f='${Package} ${Status}\n' | grep installed
```

### Repository Management (APT)
```bash
cat /etc/apt/sources.list              # main repo list
ls /etc/apt/sources.list.d/           # additional repos

# Add a repository
sudo add-apt-repository ppa:user/ppa-name              # PPA (Ubuntu)
sudo add-apt-repository "deb [arch=amd64] URL focal main"

# Add GPG key for repo
curl -fsSL https://example.com/key.gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/example.gpg

# Pin package version (prevent upgrade)
echo "nginx hold" | sudo dpkg --set-selections
sudo apt-mark hold nginx
sudo apt-mark unhold nginx
apt-mark showhold
```

---

## DNF / YUM — RHEL/CentOS/Fedora

```bash
# dnf is the modern replacement for yum (RHEL 8+, Fedora)
sudo dnf update                        # update all packages
sudo dnf install nginx                 # install
sudo dnf remove nginx                  # remove
sudo dnf search nginx                  # search
sudo dnf info nginx                    # package info
sudo dnf list installed                # all installed
sudo dnf list available                # all available
sudo dnf provides /usr/sbin/nginx     # which package provides file
sudo dnf history                       # transaction history
sudo dnf history undo 5               # undo transaction 5
sudo dnf autoremove                    # remove unused deps
sudo dnf clean all                     # clean cache

# Groups
sudo dnf group list                    # list package groups
sudo dnf group install "Development Tools"

# Repositories
sudo dnf repolist                      # list enabled repos
sudo dnf config-manager --add-repo URL
sudo dnf config-manager --enable repo-name
sudo dnf config-manager --disable repo-name

# RPM (low-level)
rpm -qa                                # list all installed RPMs
rpm -qi nginx                          # package info
rpm -ql nginx                          # files in package
rpm -qf /usr/sbin/nginx               # which package owns file
rpm -i package.rpm                    # install local RPM
rpm -U package.rpm                    # upgrade or install
rpm -e nginx                           # erase/remove
rpm --verify nginx                     # verify integrity of installed package
```

---

## Snap

```bash
snap find nginx                        # search snap store
snap install nginx                     # install
snap install --classic code           # classic confinement (more access)
snap list                              # list installed snaps
snap info nginx                        # info and versions
snap refresh                           # update all snaps
snap refresh nginx                     # update specific
snap remove nginx                      # remove
snap revert nginx                      # revert to previous revision
snap services nginx                    # list snap services
snap logs nginx                        # view snap logs
```

---

## Flatpak

```bash
flatpak install flathub com.spotify.Client   # install from Flathub
flatpak list                                  # list installed
flatpak update                               # update all
flatpak remove com.spotify.Client           # remove
flatpak run com.spotify.Client              # run
flatpak remote-list                          # list remotes
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

---

## Compiling from Source

When a package isn't in any repo:

```bash
# 1. Install build tools
sudo apt install build-essential gcc make cmake  # Debian/Ubuntu
sudo dnf groupinstall "Development Tools"         # RHEL

# 2. Download source
wget https://example.com/app-1.0.tar.gz
tar -xzvf app-1.0.tar.gz
cd app-1.0/

# 3. Configure (checks deps, sets install prefix)
./configure --prefix=/usr/local
./configure --help                  # see available options

# 4. Compile
make -j$(nproc)                    # parallel build using all CPU cores

# 5. Install
sudo make install

# 6. Uninstall (if Makefile supports it)
sudo make uninstall
```

---

## Lab Exercises

**Exercise 1** (Debian/Ubuntu): Install, inspect, remove a package.
```bash
sudo apt update
sudo apt install tree
which tree && tree --version
dpkg -L tree                          # what files did it install?
dpkg -s tree                          # show package status
sudo apt remove tree
sudo apt purge tree
sudo apt autoremove
```

**Exercise 2**: Find what package owns a file.
```bash
dpkg -S /usr/bin/curl                 # Debian
# or
rpm -qf /usr/bin/curl                 # RHEL
```

**Exercise 3**: Add a third-party repo (Docker example, Ubuntu).
```bash
sudo apt update
sudo apt install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

**Exercise 4**: Hold a package at its current version.
```bash
sudo apt-mark hold nginx
apt-mark showhold
sudo apt upgrade                      # nginx will be skipped
sudo apt-mark unhold nginx
```

**Exercise 5**: List all manually installed packages (not auto-installed).
```bash
apt-mark showmanual                   # Debian/Ubuntu
```

---

## Gotchas / Traps
- Never run `apt upgrade` without `apt update` first — you'll get stale package lists.
- `apt remove` leaves config files; `apt purge` removes them. Matters for reinstall scenarios.
- `sudo apt upgrade` vs `full-upgrade`: `upgrade` never removes packages; `full-upgrade` will if needed to resolve conflicts.
- `dpkg -i` does NOT resolve dependencies — if deps are missing, it fails. Use `apt install ./file.deb` instead (it resolves deps).
- `rpm -i` and `rpm -U` differ: `-i` fails if package already installed; `-U` upgrades or installs fresh.
- Mixing package sources (official + PPA + manual) can cause dependency conflicts — be careful.
- On RHEL, never use `yum` and `rpm -i` to manage the same package — inconsistent state.
