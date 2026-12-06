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

Open **Preferences → Check for updates** to check for a newer stable version. If you installed JumperBlock before the move to this download repository, download the current installer here and install it over your existing version once. Subsequent versions can check this repository from the app.

If an install or update fails, include your operating system, JumperBlock version, and the error in a [support request](https://github.com/pedrogcfdev/jumperblock-releases/issues/new/choose).
