# CloudDrive Pro

**CloudDrive Pro** is a Windows desktop application for connecting and managing cloud storage accounts as virtual drives in Windows File Explorer.

- **Version:** 1.0.0
- **Release status:** Stable
- **Tested platform:** Windows 11
- **GitHub:** [Ahmed-ProGenius/CloudDrivePro](https://github.com/Ahmed-ProGenius/CloudDrivePro)

> CloudDrive Pro is distributed as a Windows installer. The application source code is not included in this public repository.

## Download

Download **CloudDrivePro-Setup-v1.0.0.exe** from the [GitHub Releases](https://github.com/Ahmed-ProGenius/CloudDrivePro/releases) page.

Run the installer and follow its on-screen instructions.

## Features

CloudDrive Pro v1.0.0 includes:

- Connect and manage multiple cloud accounts.
- Mount cloud storage as virtual drives in Windows Explorer.
- Built-in file manager.
- Upload and download transfer manager.
- Transfer progress, speed, and estimated time remaining (ETA).
- Cache management.
- Automatic mounting and Windows startup options.
- System tray support.
- Dark and light themes.
- Diagnostics and health reports.

## Supported Providers and Protocols

- MEGA
- Google Drive
- Microsoft OneDrive
- Dropbox
- Box
- pCloud
- WebDAV
- FTP
- SFTP
- Amazon S3

Provider availability and behavior may depend on the provider's service, account permissions, and configuration.

## System Requirements

- Windows 11 (tested).
- Internet connection for cloud services.
- Required supporting components may depend on the installation and configuration. CloudDrive Pro uses **rclone** for cloud operations and **WinFsp** for virtual filesystem mounting.

Windows 10 compatibility has not been confirmed.

## Getting Started

1. Download the installer from [GitHub Releases](https://github.com/Ahmed-ProGenius/CloudDrivePro/releases).
2. Run `CloudDrivePro-Setup-v1.0.0.exe`.
3. Complete the installation.
4. Open CloudDrive Pro.
5. Add and configure a cloud account.
6. Mount the account and access its files through the assigned Windows drive.

## Diagnostics

CloudDrive Pro includes a diagnostics feature that checks application components, configured accounts, mounted drives, and read-only connectivity. Its read-only diagnostics do not perform real cloud uploads or downloads, so successful diagnostics alone do not verify write operations.

## Support and Issues

Bug reports and feature requests may be submitted through [GitHub Issues](https://github.com/Ahmed-ProGenius/CloudDrivePro/issues).

Issues may be reviewed and addressed by the owners as time permits. There is no guarantee that every issue or feature request will receive a response or be fixed.

Please do not post passwords, API keys, access tokens, or other sensitive account information in issues.

## License and Ownership

CloudDrive Pro is proprietary software. All rights are reserved by the copyright holders identified in the [`LICENSE`](LICENSE) file.

The public availability of this repository or installer does not grant permission to copy, modify, redistribute, sublicense, or commercially exploit the software.

## Disclaimer

CloudDrive Pro is an independent application and is not affiliated with, endorsed by, or sponsored by the cloud storage providers listed above. Their names and trademarks belong to their respective owners.
