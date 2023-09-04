# How To Install Localrelay

## Supported platforms
- Windows `amd64`, `32bit`: `zip (with exe)` or `msi`
- Linux `amd64`, `32bit`, `arm64`: `tar.gz`, `deb`, `termux.deb`, `rpm`, `zst`
- Mac/Darwin `amd64`, `arm64`: `tar.gz`
- Android *(use linux's `arm64` `tar.gz`)*
- FreeBSD, NetBSD, OpenBSD, Solaris *(check releases)*

## Install On Windows

It is highly recommended to **INSTALL THE MSI INSTALLER** instead of downloading the zip containing the exe. If you do not know how to securely setup Window's service permissions please use the msi. Otherwise you are solely responsible for the security of your installation. 

### Installation & Updating
1.  Download
[`localrelay.msi`](https://github.com/go-compile/localrelay/releases/latest/download/localrelay.msi)
2. Execute the installer.
3. Open a new terminal and run `localrelay start` or `localrelay restart`

## Install Using Choco (Windows)
```
choco install localrelay
```

## Install On Linux

You can either use your built in packaging system or use the following universal install guide.

### Universal Linux Guide
```
# Download x64 bit localrelay
wget -O ./localrelay https://github.com/go-compile/localrelay/releases/latest/download/localrelay_Linux_x86_64.tar.gz

# Give the binary executable permissions
chmod +x ./localrelay

# Change the owner user and group to root
sudo chown root:root ./localrelay

sudo mv ./localrelay /usr/bin/
```

### Universal Arm64 Linux Guide
```
# Download arm64 bit localrelay
wget -O ./localrelay https://github.com/go-compile/localrelay/releases/latest/download/localrelay_Linux_arm64.tar.gz

# Give the binary executable permissions
chmod +x ./localrelay

# Change the owner user and group to root
sudo chown root:root ./localrelay

sudo mv ./localrelay /usr/bin/
```
