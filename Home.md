<html><head></head><body><h1>Kernel MSM-5.15 Wiki</h1>
<h2>Table of Contents</h2>
<ol>
<li><a href="#overview">Overview</a></li>
<li><a href="#supported-devices">Supported Devices</a></li>
<li><a href="#features">Features</a></li>
<li><a href="#getting-started">Getting Started</a></li>
<li><a href="#github-actions-build-system">GitHub Actions Build System</a></li>
<li><a href="#build-configuration-options">Build Configuration Options</a></li>
<li><a href="#kernelsu-integration">KernelSU Integration</a></li>
<li><a href="#toolchain-options">Toolchain Options</a></li>
<li><a href="#telegram-bot-integration">Telegram Bot Integration</a></li>
<li><a href="#manual-building">Manual Building</a></li>
<li><a href="#troubleshooting">Troubleshooting</a></li>
<li><a href="#contributing">Contributing</a></li>
<li><a href="#license-information">License Information</a></li>
</ol>
<hr>
<h2>Overview</h2>
<p>The <strong>kernel_msm-5.15</strong> repository is a comprehensive kernel source and build system specifically designed for Redmi Note 12 4G NFC devices. Built on the Linux kernel 5.15 (msm-5.15 branch), this project provides automated building capabilities through GitHub Actions, extensive KernelSU support, and advanced customization options.</p>
<h3>Key Highlights</h3>
<ul>
<li><strong>Automated Cloud Building</strong>: No local setup required</li>
<li><strong>Multiple KernelSU Variants</strong>: Including SukiSU-Ultra with SUSFS support</li>
<li><strong>Flexible Toolchain Options</strong>: Support for multiple Clang compilers</li>
<li><strong>Telegram Integration</strong>: Automatic delivery of built kernels</li>
<li><strong>Advanced Security Features</strong>: SUSFS implementation for enhanced stealth</li>
</ul>
<hr>
<h2>Supported Devices</h2>

Device | Codename | Model
-- | -- | --
Redmi Note 12 4G NFC | topaz | M2101K7AG
Redmi Note 12 4G NFC | tapas | M2101K7BG


<h3>Message Format</h3>
<p>The bot sends formatted messages including:</p>
<ul>
<li>Build completion status</li>
<li>Build date and time</li>
<li>KernelSU variant information</li>
<li>Download link for the kernel</li>
</ul>
<hr>
<h2>Manual Building</h2>
<h3>Prerequisites</h3>
<pre><code class="language-bash"># Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y build-essential bc curl flex cpio rsync git zip \
                        dwarves libelf-dev gcc-aarch64-linux-gnu libssl-dev \
                        python3 clang lld llvm llvm-dev

# Arch Linux
sudo pacman -S base-devel bc curl flex cpio rsync git zip \
               libelf gcc python clang lld llvm
</code></pre>
<h3>Build Steps</h3>
<ol>
<li>
<p><strong>Clone Repository</strong></p>
<pre><code class="language-bash">git clone https://github.com/topnotchfreaks/kernel_msm-5.15.git
cd kernel_msm-5.15
</code></pre>
</li>
<li>
<p><strong>Setup Toolchain</strong></p>
<pre><code class="language-bash"># Download and extract your preferred Clang
wget &lt;clang_url&gt;
tar -xf clang.tar.gz
export PATH="$(pwd)/clang/bin:$PATH"
</code></pre>
</li>
<li>
<p><strong>Configure Build</strong></p>
<pre><code class="language-bash">export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-
export CLANG_TRIPLE=aarch64-linux-gnu-
make O=out gki_defconfig
</code></pre>
</li>
<li>
<p><strong>Build Kernel</strong></p>
<pre><code class="language-bash">make O=out ARCH=arm64 LLVM=1 LTO=thin -j$(nproc)
</code></pre>
</li>
<li>
<p><strong>Package with AnyKernel3</strong></p>
<pre><code class="language-bash">git clone https://github.com/topnotchfreaks/AnyKernel3.git
cp out/arch/arm64/boot/Image AnyKernel3/
cd AnyKernel3
zip -r9 ../kernel.zip * -x .git/*
</code></pre>
</li>
</ol>
<hr>
<h2>Troubleshooting</h2>
<h3>Common Issues</h3>
<h4>Build Failures</h4>
<p><strong>Problem</strong>: Compilation errors</p>
<pre><code>Solution:
1. Check toolchain installation
2. Verify source code integrity
3. Review build logs for specific errors
4. Try different compiler options
</code></pre>
<p><strong>Problem</strong>: Out of memory errors</p>
<pre><code>Solution:
1. Increase swap space (GitHub Actions uses 20GB)
2. Reduce parallel jobs (-j parameter)
3. Use LTO=thin instead of LTO=full
</code></pre>
<h4>GitHub Actions Issues</h4>
<p><strong>Problem</strong>: Workflow not triggering</p>
<pre><code>Solution:
1. Ensure Actions are enabled in your fork
2. Check workflow syntax
3. Verify permissions
</code></pre>
<p><strong>Problem</strong>: Private repository access</p>
<pre><code>Solution:
1. Set kernelPrivateSource to true
2. Add PRIVATE_REPO_TOKEN secret
3. Verify token permissions
</code></pre>
<h4>KernelSU Issues</h4>
<p><strong>Problem</strong>: KernelSU not working</p>
<pre><code>Solution:
1. Verify defconfig includes KSU options
2. Check patch application
3. Ensure proper KPM patching
4. Verify SUSFS configuration
</code></pre>
<h3>Debug Tips</h3>
<ol>
<li>
<p><strong>Enable verbose logging</strong></p>
<pre><code class="language-bash">export V=1
make O=out ARCH=arm64 LLVM=1 V=1 -j$(nproc)
</code></pre>
</li>
<li>
<p><strong>Check configuration</strong></p>
<pre><code class="language-bash">make O=out ARCH=arm64 menuconfig
</code></pre>
</li>
<li>
<p><strong>Verify toolchain</strong></p>
<pre><code class="language-bash">clang --version
aarch64-linux-gnu-gcc --version
</code></pre>
</li>
</ol>
<hr>
<h2>Contributing</h2>
<h3>Development Workflow</h3>
<ol>
<li><strong>Fork the repository</strong></li>
<li><strong>Create feature branch</strong>
<pre><code class="language-bash">git checkout -b feature/new-feature
</code></pre></li>
<li><strong>Make changes and test</strong></li>
<li><strong>Submit pull request</strong></li>
</ol>
<h3>Contribution Guidelines</h3>
<ul>
<li>Follow existing code style</li>
<li>Test changes thoroughly</li>
<li>Update documentation as needed</li>
<li>Include clear commit messages</li>
<li>Ensure GitHub Actions pass</li>
</ul>
<h3>Areas for Contribution</h3>
<ul>
<li>Device-specific optimizations</li>
<li>Security patches</li>
<li>Performance improvements</li>
<li>Documentation updates</li>
<li>Bug fixes</li>
<li>New feature implementations</li>
</ul>
<hr>
<h2>License Information</h2>
<h3>Dual Licensing Structure</h3>
<p>This repository uses a dual-licensing approach:</p>
<h4>Kernel Source Code</h4>
<ul>
<li><strong>License</strong>: GNU General Public License v2.0 (GPLv2)</li>
<li><strong>File</strong>: <code>LICENSE</code></li>
<li><strong>Scope</strong>: All kernel source code and modifications</li>
</ul>
<h4>Build Scripts and Automation</h4>
<ul>
<li><strong>License</strong>: GNU General Public License v3.0 (GPLv3)</li>
<li><strong>File</strong>: <code>builder/LICENSE</code></li>
<li><strong>Scope</strong>: GitHub Actions workflows, build scripts, automation tools</li>
</ul>
<h3>Compliance Notes</h3>
<ul>
<li>Any modifications to kernel source must be released under GPLv2</li>
<li>Build script modifications must be released under GPLv3</li>
<li>Attribution to original authors must be maintained</li>
<li>Source code availability requirements apply</li>
</ul>
<hr>
<h2>Acknowledgments</h2>
<h3>Core Contributors</h3>
<ul>
<li><strong>@PhamtomK12</strong> - Original Kernel Builder Owner</li>
<li><strong>@ssocozy</strong> - Development contributor</li>
<li><strong>@NVG-064</strong> - Development contributor</li>
<li><strong>@ShirkNeko</strong> - SukiSU integration</li>
<li><strong>@thewildjames</strong> - Development contributor</li>
</ul>
<h3>Special Thanks</h3>
<ul>
<li>Qualcomm for MSM platform support</li>
<li>LineageOS community for patches</li>
<li>KernelSU developers</li>
<li>Android kernel community</li>
</ul>
<hr>
<h2>Support and Resources</h2>
<h3>Getting Help</h3>
<ul>
<li><strong>Issues</strong>: Use GitHub Issues for bug reports</li>
<li><strong>Discussions</strong>: Use GitHub Discussions for questions</li>
<li><strong>Documentation</strong>: Refer to this wiki for guidance</li>
</ul>
<h3>External Resources</h3>
<ul>
<li><a href="https://source.android.com/devices/architecture/kernel">Android Kernel Development</a></li>
<li><a href="https://kernelsu.org/">KernelSU Documentation</a></li>
<li><a href="https://clang.llvm.org/docs/">Clang Documentation</a></li>
<li><a href="https://git-scm.com/doc">Git Documentation</a></li>
</ul>
<h3>Disclaimer</h3>
<p>This project is intended for advanced users and developers. Flashing custom kernels may void device warranties or cause unintended behavior. Always backup your data and proceed with caution.</p>
<hr>
<p><em>Last Updated: June 2025</em></p></body></html># Kernel MSM-5.15 Wiki

## Table of Contents

1. [[Overview](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#overview)](#overview)
2. [[Supported Devices](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#supported-devices)](#supported-devices)
3. [[Features](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#features)](#features)
4. [[Getting Started](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#getting-started)](#getting-started)
5. [[GitHub Actions Build System](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#github-actions-build-system)](#github-actions-build-system)
6. [[Build Configuration Options](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#build-configuration-options)](#build-configuration-options)
7. [[KernelSU Integration](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#kernelsu-integration)](#kernelsu-integration)
8. [[Toolchain Options](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#toolchain-options)](#toolchain-options)
9. [[Telegram Bot Integration](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#telegram-bot-integration)](#telegram-bot-integration)
10. [[Manual Building](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#manual-building)](#manual-building)
11. [[Troubleshooting](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#troubleshooting)](#troubleshooting)
12. [[Contributing](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#contributing)](#contributing)
13. [[License Information](https://github.com/topnotchfreaks/kernel_msm-5.15/wiki/_new#license-information)](#license-information)

---

## Overview

The **kernel_msm-5.15** repository is a comprehensive kernel source and build system specifically designed for Redmi Note 12 4G NFC devices. Built on the Linux kernel 5.15 (msm-5.15 branch), this project provides automated building capabilities through GitHub Actions, extensive KernelSU support, and advanced customization options.

### Key Highlights
- **Automated Cloud Building**: No local setup required
- **Multiple KernelSU Variants**: Including SukiSU-Ultra with SUSFS support
- **Flexible Toolchain Options**: Support for multiple Clang compilers
- **Telegram Integration**: Automatic delivery of built kernels
- **Advanced Security Features**: SUSFS implementation for enhanced stealth

---

## Supported Devices

| Device | Codename | Model |
|--------|----------|-------|
| Redmi Note 12 4G NFC | topaz | M2101K7AG |
| Redmi Note 12 4G NFC | tapas | M2101K7BG |

### Architecture
- **Platform**: Qualcomm MSM
- **Architecture**: ARM64 (aarch64)
- **Kernel Version**: Linux 5.15.x

---

## Features

### Core Features
- **Linux Kernel 5.15**: Latest stable kernel base
- **GKI Compliance**: Generic Kernel Image support
- **Device-Specific Optimizations**: Tailored for topaz/tapas hardware
- **Security Patches**: Regular security updates and fixes
- **Performance Optimizations**: Enhanced performance tuning

### Advanced Features
- **KernelSU Support**: Multiple variants available
- **SUSFS Integration**: Advanced hiding capabilities
- **Custom Patches**: LineageOS disguise and other enhancements
- **Flexible Building**: Multiple compiler options
- **Automated Testing**: CI/CD integration

---

## Getting Started

### Prerequisites
- GitHub account
- Basic understanding of Android kernels
- (Optional) Telegram account for automated delivery

### Quick Start Guide

1. **Fork the Repository**
   ```
   Click "Fork" button on the main repository page
   ```

2. **Enable GitHub Actions**
   - Go to your fork's "Actions" tab
   - Click "I understand my workflows, go ahead and enable them"

3. **Configure Secrets** (Optional)
   - Go to Settings → Secrets and variables → Actions
   - Add required secrets for Telegram integration

4. **Trigger Your First Build**
   - Navigate to Actions tab
   - Select "Build kernels" workflow
   - Click "Run workflow"
   - Configure your build parameters

---

## GitHub Actions Build System

### Workflow Overview

The build system consists of two main jobs:

1. **Set-repos**: Repository parsing and setup
2. **Build-Kernel**: Main kernel compilation process

### Build Process Steps

1. **Workspace Setup**
   - Environment preparation
   - Package installation
   - Swap configuration (20GB)

2. **Source Code Management**
   - Kernel source cloning
   - Branch selection
   - Private repository support

3. **Toolchain Setup**
   - Dynamic toolchain fetching
   - Compiler verification
   - Path configuration

4. **Kernel Configuration**
   - Defconfig generation
   - Custom configuration application
   - KernelSU integration

5. **Compilation**
   - Multi-threaded building
   - LTO optimization
   - LLVM toolchain usage

6. **Post-Processing**
   - KPM patching (if applicable)
   - AnyKernel3 packaging
   - Artifact generation

---

## Build Configuration Options

### Required Parameters

| Parameter | Description | Default | Example |
|-----------|-------------|---------|---------|
| `kernelSourceURL` | Source repository URL | topnotchfreaks/kernel_msm-5.15 | Custom repo URL |
| `kernelDevice` | Target device | gki | topaz, tapas |
| `kernelSourceName` | Source name identifier | kernel_msm-5.15 | Custom name |

### Optional Parameters

| Parameter | Description | Default | Options |
|-----------|-------------|---------|---------|
| `kernelPrivateSource` | Private repo access | false | true/false |
| `kernelBranch` | Source branch | codelinaro | Any branch |
| `localVersion` | Custom version suffix | "" | -mybuild |

### Advanced Options

| Parameter | Description | Default | Options |
|-----------|-------------|---------|---------|
| `kernelSUChoice` | KernelSU variant | SukiSU-Ultra-SuSFS-stable | None, SukiSU variants |
| `clangCompiler` | Compiler selection | Greenforce Clang | ZyC, Greenforce, TopNotchFreaks |

---

## KernelSU Integration

### Available Variants

#### 1. SukiSU-Ultra-SuSFS-stable
- **Description**: Stable SUSFS implementation
- **Features**: Enhanced hiding, stable operation
- **Recommended for**: Daily use, production

#### 2. SukiSU-Ultra-SuSFS-dev
- **Description**: Development SUSFS version
- **Features**: Latest features, experimental
- **Recommended for**: Testing, development

#### 3. None
- **Description**: Standard kernel without KernelSU
- **Features**: Clean kernel build
- **Recommended for**: Non-root usage

### SUSFS Features

When KernelSU is enabled, the following SUSFS features are automatically configured:

- **Magic Mount Hiding**: `CONFIG_KSU_SUSFS_HAS_MAGIC_MOUNT=y`
- **Path Suspicion**: `CONFIG_KSU_SUSFS_SUS_PATH=y`
- **Mount Suspicion**: `CONFIG_KSU_SUSFS_SUS_MOUNT=y`
- **Kstat Suspicion**: `CONFIG_KSU_SUSFS_SUS_KSTAT=y`
- **Umount Attempts**: `CONFIG_KSU_SUSFS_TRY_UMOUNT=y`
- **Uname Spoofing**: `CONFIG_KSU_SUSFS_SPOOF_UNAME=y`
- **Cmdline Spoofing**: `CONFIG_KSU_SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG=y`
- **Open Redirection**: `CONFIG_KSU_SUSFS_OPEN_REDIRECT=y`

---

## Toolchain Options

### Available Compilers

#### 1. ZyC Clang
- **Repository**: ZyCromerZ/Clang
- **Features**: Performance optimized
- **Target**: Latest release

#### 2. Greenforce Clang
- **Repository**: greenforce-project/greenforce_clang
- **Features**: Stability focused
- **Target**: Latest release

#### 3. TopNotchFreaks Clang
- **Repository**: topnotchfreaks/clang
- **Features**: Custom optimizations
- **Target**: Latest release

### Compiler Configuration

The build system automatically:
- Fetches the latest compiler release
- Extracts and configures paths
- Sets up LLVM environment variables
- Verifies compiler functionality

---

## Telegram Bot Integration

### Setup Process

#### 1. Create Telegram Bot
```
1. Message @BotFather on Telegram
2. Send "/newbot" command
3. Follow prompts to create bot
4. Save the provided bot token
```

#### 2. Get Chat ID
```
1. Start chat with your bot
2. Send any message
3. Visit: https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates
4. Find your chat ID in the response
```

#### 3. Configure GitHub Secrets

Navigate to your repository: **Settings** → **Secrets and variables** → **Actions**

Add the following secrets:

| Secret Name | Description | Example |
|-------------|-------------|---------|
| `TELEGRAM_BOT_TOKEN` | Bot API token | 1234567890:ABCdefGHI... |
| `TELEGRAM_USER_ID` | Your chat ID | 123456789 |

### Message Format

The bot sends formatted messages including:
- Build completion status
- Build date and time
- KernelSU variant information
- Download link for the kernel

---

## Manual Building

### Prerequisites

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y build-essential bc curl flex cpio rsync git zip \
                        dwarves libelf-dev gcc-aarch64-linux-gnu libssl-dev \
                        python3 clang lld llvm llvm-dev

# Arch Linux
sudo pacman -S base-devel bc curl flex cpio rsync git zip \
               libelf gcc python clang lld llvm
```

### Build Steps

1. **Clone Repository**
   ```bash
   git clone https://github.com/topnotchfreaks/kernel_msm-5.15.git
   cd kernel_msm-5.15
   ```

2. **Setup Toolchain**
   ```bash
   # Download and extract your preferred Clang
   wget <clang_url>
   tar -xf clang.tar.gz
   export PATH="$(pwd)/clang/bin:$PATH"
   ```

3. **Configure Build**
   ```bash
   export ARCH=arm64
   export CROSS_COMPILE=aarch64-linux-gnu-
   export CLANG_TRIPLE=aarch64-linux-gnu-
   make O=out gki_defconfig
   ```

4. **Build Kernel**
   ```bash
   make O=out ARCH=arm64 LLVM=1 LTO=thin -j$(nproc)
   ```

5. **Package with AnyKernel3**
   ```bash
   git clone https://github.com/topnotchfreaks/AnyKernel3.git
   cp out/arch/arm64/boot/Image AnyKernel3/
   cd AnyKernel3
   zip -r9 ../kernel.zip * -x .git/*
   ```

---

## Troubleshooting

### Common Issues

#### Build Failures

**Problem**: Compilation errors
```
Solution:
1. Check toolchain installation
2. Verify source code integrity
3. Review build logs for specific errors
4. Try different compiler options
```

**Problem**: Out of memory errors
```
Solution:
1. Increase swap space (GitHub Actions uses 20GB)
2. Reduce parallel jobs (-j parameter)
3. Use LTO=thin instead of LTO=full
```

#### GitHub Actions Issues

**Problem**: Workflow not triggering
```
Solution:
1. Ensure Actions are enabled in your fork
2. Check workflow syntax
3. Verify permissions
```

**Problem**: Private repository access
```
Solution:
1. Set kernelPrivateSource to true
2. Add PRIVATE_REPO_TOKEN secret
3. Verify token permissions
```

#### KernelSU Issues

**Problem**: KernelSU not working
```
Solution:
1. Verify defconfig includes KSU options
2. Check patch application
3. Ensure proper KPM patching
4. Verify SUSFS configuration
```

### Debug Tips

1. **Enable verbose logging**
   ```bash
   export V=1
   make O=out ARCH=arm64 LLVM=1 V=1 -j$(nproc)
   ```

2. **Check configuration**
   ```bash
   make O=out ARCH=arm64 menuconfig
   ```

3. **Verify toolchain**
   ```bash
   clang --version
   aarch64-linux-gnu-gcc --version
   ```

---

## Contributing

### Development Workflow

1. **Fork the repository**
2. **Create feature branch**
   ```bash
   git checkout -b feature/new-feature
   ```
3. **Make changes and test**
4. **Submit pull request**

### Contribution Guidelines

- Follow existing code style
- Test changes thoroughly
- Update documentation as needed
- Include clear commit messages
- Ensure GitHub Actions pass

### Areas for Contribution

- Device-specific optimizations
- Security patches
- Performance improvements
- Documentation updates
- Bug fixes
- New feature implementations

---

## License Information

### Dual Licensing Structure

This repository uses a dual-licensing approach:

#### Kernel Source Code
- **License**: GNU General Public License v2.0 (GPLv2)
- **File**: `LICENSE`
- **Scope**: All kernel source code and modifications

#### Build Scripts and Automation
- **License**: GNU General Public License v3.0 (GPLv3)
- **File**: `builder/LICENSE`
- **Scope**: GitHub Actions workflows, build scripts, automation tools

### Compliance Notes

- Any modifications to kernel source must be released under GPLv2
- Build script modifications must be released under GPLv3
- Attribution to original authors must be maintained
- Source code availability requirements apply

---

## Acknowledgments

### Core Contributors
- **@PhamtomK12** - Original Kernel Builder Owner
- **@ssocozy** - Development contributor
- **@NVG-064** - Development contributor  
- **@ShirkNeko** - SukiSU integration
- **@thewildjames** - Development contributor

### Special Thanks
- Qualcomm for MSM platform support
- LineageOS community for patches
- KernelSU developers
- Android kernel community

---

## Support and Resources

### Getting Help
- **Issues**: Use GitHub Issues for bug reports
- **Discussions**: Use GitHub Discussions for questions
- **Documentation**: Refer to this wiki for guidance

### External Resources
- [[Android Kernel Development](https://source.android.com/devices/architecture/kernel)](https://source.android.com/devices/architecture/kernel)
- [[KernelSU Documentation](https://kernelsu.org/)](https://kernelsu.org/)
- [[Clang Documentation](https://clang.llvm.org/docs/)](https://clang.llvm.org/docs/)
- [[Git Documentation](https://git-scm.com/doc)](https://git-scm.com/doc)

### Disclaimer
This project is intended for advanced users and developers. Flashing custom kernels may void device warranties or cause unintended behavior. Always backup your data and proceed with caution.

---

*Last Updated: June 2025*