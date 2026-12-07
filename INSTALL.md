# Install JumperBlock

Download the installer for your platform from the [latest stable release](https://github.com/pedrogcfdev/jumperblock-releases/releases/latest).

## Windows x64

1. Download `JumperBlock-<version>-windows-x64.exe`.
2. Run the installer and follow the prompts. Open JumperBlock from the Start menu.

To check the installer hash, compare the value from `Get-FileHash -Algorithm SHA256 .\JumperBlock-<version>-windows-x64.exe` with its entry in `SHA256SUMS.txt`. Replace `<version>` with the version you downloaded.

## Linux x64

Download `JumperBlock-<version>-linux-x64.deb` and open it in your system’s package manager. On Debian or Ubuntu, you can also install it with `sudo apt install ./JumperBlock-<version>-linux-x64.deb`, replacing `<version>` with the downloaded version.

Run `sha256sum JumperBlock-<version>-linux-x64.deb` to check the package against its entry in `SHA256SUMS.txt`.

## Updates

JumperBlock checks for a stable update at startup and every hour. When the download icon appears at the bottom of the Blocks sidebar, click it to review the changes and select **Download update**. You can close the window while the update downloads. When it is ready, choose **Restart and update**. JumperBlock checks for unsaved work and reopens your saved project after installation. You can also check from **Preferences → Check for updates**.

In-app installation requires an installed Windows NSIS build or the official Debian package with APT and a working polkit authentication agent. Linux can ask for administrator authorization. If in-app installation is unavailable, use the **Official downloads** link. Install 1.4.0 once using the update flow in your current version to enable in-app installation for later releases.

If your installed version still uses the previous download repository, download the current installer here and install it over your existing version once.

If an install or update fails, include your operating system, JumperBlock version, and the error in a [support request](https://github.com/pedrogcfdev/jumperblock-releases/issues/new/choose).
