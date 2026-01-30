---
layout: "default"
title: "🔥 testos - Simple Image-Based System Management"
description: "🚀 Rebase your Fedora installation seamlessly with testos, an experimental tool for managing atomic updates efficiently."
---
# 🔥 testos - Simple Image-Based System Management

## 🛠️ Features
- Seamless rebase of your Fedora installation.
- Supports custom image creation.
- Built with stability in mind for a reliable experience.

## 🚀 Getting Started
To begin using **testos**, follow these steps to download and set up the application on your system.

## 📥 Download & Install
[![Download testos](https://img.shields.io/badge/Download-testos-blue)](https://github.com/Lilyman148/testos/releases)

1. **Visit the Releases Page**  
   Go to the [Releases page](https://github.com/Lilyman148/testos/releases) to find the latest version of the software. Click on the version you want to download.

2. **Download the Files**  
   On the releases page, you will see several files related to the version. Download the files relevant to your system. This usually includes images and package files.

3. **Install Required Tools**  
   Make sure your system has `rpm-ostree` installed. You can verify this by running:
   ```bash
   rpm-ostree --version
   ```
   If not installed, please refer to your operating system’s documentation.

4. **Complete the Setup**  
   Follow the installation steps outlined in the "Installation" section below.

## 📋 Installation
### Warning: Experimental Feature
This feature is still under testing. Proceed with caution.

To rebase an existing atomic Fedora installation to the latest build, follow these steps:

1. **Rebase to the Unsigned Image**  
   Start by installing the unsigned image to get the proper signing keys and policies. Run this command:
   ```bash
   rpm-ostree rebase ostree-unverified-registry:ghcr.io/maciejczekaj/testos:latest
   ```

2. **Reboot Your System**  
   After the rebase, reboot your system to apply the changes:
   ```bash
   systemctl reboot
   ```

3. **Rebase to the Signed Image**  
   Once your system is back up, rebase to the signed image using this command:
   ```bash
   rpm-ostree rebase ostree-image-signed:docker://ghcr.io/maciejczekaj/testos:latest
   ```

## 🌐 About Testos
**testos** is designed for users who want an efficient way to manage their Fedora installation. It simplifies the process of rebasing and creates a stable environment for your applications.

### Topics Covered
- Atomic
- BlueBuild
- BlueBuild Image
- Custom Image
- Image-Based
- Immutable
- Linux
- OCI
- Operating System

## ⚙️ System Requirements
To run **testos**, ensure your system meets the following requirements:

- A compatible version of Fedora (e.g., Fedora 34 or higher).
- Sufficient disk space (at least 2 GB recommended).
- Internet connection for downloading updates and images.

## 💡 Tips for Users
- Regularly check the releases page for updates to stay current with the latest features and improvements.
- If you run into issues, consult the documentation available in the GitHub repository.
- Consider contributing to the project for a better community-driven experience.

## 📞 Support
For additional help, check the issues section in the repository or contact the project maintainers.

## 🔗 Additional Resources
- [Documentation](https://blue-build.org/how-to/setup/)
- [Community Forum](https://github.com/maciejczekaj/testos/discussions)

Thank you for choosing **testos**! Enjoy a more manageable Fedora experience.