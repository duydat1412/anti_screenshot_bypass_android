# Android FLAG_SECURE Security Research Guide 🔒🔍

## ⚠️ Legal Disclaimer

**FOR EDUCATIONAL AND SECURITY RESEARCH PURPOSES ONLY**

This documentation is intended solely for:
- Security researchers studying Android's display protection mechanisms
- Developers understanding FLAG_SECURE implementation
- Educational purposes in controlled environments

**Important Notice:**
- Always conduct research on personal test devices
- Respect application Terms of Service and applicable laws
- The author assumes no liability for misuse, device damage, data loss, or account restrictions
- Unauthorized circumvention of security measures may violate laws in your jurisdiction

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Technical Background](#technical-background)
3. [Prerequisites](#prerequisites)
4. [Implementation Guide](#implementation-guide)
5. [Root Detection Mitigation](#root-detection-mitigation)
6. [Security Implications](#security-implications)
7. [Troubleshooting](#troubleshooting)
8. [Contributing](#contributing)

---

## 🎯 Overview

### What is FLAG_SECURE?

`WindowManager.LayoutParams.FLAG_SECURE` is an Android system flag that prevents:
- Screenshot capture
- Screen recording
- Display mirroring through non-secure channels

This flag is commonly used by:
- Banking and financial applications
- Payment processors
- DRM-protected content players
- Sensitive enterprise applications

### Research Methodology

This guide demonstrates system-level hooking using the **LSPosed Framework** to intercept the `setFlags()` API call, allowing researchers to analyze how applications implement display protection without modifying the original APK.

---

## 🔬 Technical Background

### How FLAG_SECURE Works

```java
// Application-level implementation
Window window = getWindow();
window.setFlags(
    WindowManager.LayoutParams.FLAG_SECURE,
    WindowManager.LayoutParams.FLAG_SECURE
);
```

When set, the Android system:
1. Marks the surface as secure in SurfaceFlinger
2. Blocks screenshot APIs from capturing the window
3. Excludes the window from screen recording sessions
4. Prevents display in non-secure external displays

### Hook Mechanism

The LSPosed Framework allows runtime modification of Android framework methods through:
- **Zygisk Integration**: Hooks into the app initialization process
- **Method Interception**: Intercepts `setFlags()` before execution
- **Flag Manipulation**: Removes FLAG_SECURE from the parameter

---

## 🛠️ Prerequisites

### Required Components

| Component | Version | Purpose |
|-----------|---------|---------|
| **Android Device** | 8.0+ | Test environment (dedicated device recommended) |
| **Root Access** | Magisk 24+ or KernelSU | System-level modifications |
| **LSPosed** | Zygisk variant | Framework hooking capability |
| **Xposed Module** | Compatible version | FLAG_SECURE bypass implementation |

### Recommended Setup

- **Primary Device**: Keep your main phone unmodified
- **Test Device**: Use a secondary device for security research
- **Backup**: Full device backup before proceeding
- **Knowledge**: Understanding of Android security model

---

## 🚀 Implementation Guide

### Phase 1: Environment Preparation

#### Step 1.1: Root Your Device

**Using Magisk (Recommended):**

1. Unlock bootloader (manufacturer-specific process)
2. Download appropriate Magisk APK from [official repository](https://github.com/topjohnwu/Magisk)
3. Patch boot image or install through custom recovery
4. Verify root: Run `adb shell` → `su` command

#### Step 1.2: Enable Zygisk

```bash
# Open Magisk Manager
Settings → Zygisk → Enable
Settings → Enforce DenyList → Disable (for now)

# Reboot device
adb reboot
```

#### Step 1.3: Install LSPosed Framework

1. Download **LSPosed-Zygisk** release from [GitHub](https://github.com/LSPosed/LSPosed)
2. Install via Magisk:
   - Magisk → Modules → Install from storage
   - Select downloaded `.zip` file
3. Reboot device
4. Verify installation: Look for LSPosed notification

---

### Phase 2: Module Installation

#### Step 2.1: Choose Bypass Module

**Option A: DisableFlagSecure** (Recommended for beginners)
- **Repository**: [veeti/DisableFlagSecure](https://github.com/veeti/DisableFlagSecure)
- **Pros**: Lightweight, focused functionality, stable
- **Installation**: Download APK → Install normally

**Option B: XPrivacyLua**
- **Repository**: [M66B/XPrivacyLua](https://github.com/M66B/XPrivacyLua)
- **Pros**: Comprehensive privacy controls, granular permissions
- **Installation**: Install APK → Configure FLAG_SECURE hook

**Option C: Xposed Edge Pro**
- **Repository**: Community builds available
- **Pros**: Advanced features, multiple bypass options
- **Installation**: Requires configuration file setup

#### Step 2.2: Module Configuration

```
1. Open LSPosed Manager app
2. Navigate to "Modules" section
3. Enable your chosen module
4. Configure scope (next step)
```

---

### Phase 3: Scope Configuration

#### System-Wide Bypass

**Advantages:**
- Works across all applications
- No need to specify individual apps
- Consistent behavior

**Configuration:**
```
LSPosed → Modules → [Your Module] → Scope
✅ System Framework (android)
✅ System UI (com.android.systemui)
```

#### Application-Specific Bypass

**Advantages:**
- More targeted approach
- Reduced system overhead
- Easier troubleshooting

**Configuration:**
```
LSPosed → Modules → [Your Module] → Scope
✅ Select specific apps only
Example: com.example.bankingapp
```

**Recommendation**: Start with system-wide, then narrow to specific apps if issues arise.

---

### Phase 4: Activation & Testing

#### Step 4.1: Apply Changes

```bash
# Soft reboot (faster, usually sufficient)
adb shell "su -c 'killall zygote'"

# Full reboot (recommended for first-time setup)
adb reboot
```

#### Step 4.2: Verification Tests

**Test 1: Basic Screenshot**
```
1. Open target application
2. Press Power + Volume Down
3. Verify screenshot is captured successfully
4. Check notification shade for screenshot preview
```

**Test 2: Screen Recording**
```
1. Start native screen recorder (or use ADB)
2. Navigate through target app
3. Stop recording
4. Play back video to confirm capture
```

**Test 3: ADB Screen Capture**
```bash
# Should now work on FLAG_SECURE apps
adb shell screencap -p /sdcard/test.png
adb pull /sdcard/test.png
```

#### Step 4.3: Validation

✅ **Success Indicators:**
- No "Can't take screenshot" toast messages
- Screenshots appear in gallery
- Screen recordings include app content

❌ **Failure Indicators:**
- Black screen in screenshots
- App crashes on launch
- "Unable to capture screen" errors

---

## 🛡️ Root Detection Mitigation

### Understanding Detection Methods

Modern applications employ multiple detection techniques:

1. **File-Based Detection**: Checking for `su` binary, Magisk files
2. **Process Detection**: Looking for root-related processes
3. **SafetyNet/Play Integrity**: Google's attestation APIs
4. **Native Library Checks**: JNI-level detection

### Countermeasures

#### Method 1: Shamiko (Recommended)

**Purpose**: Unmounts Magisk from specific apps

```
1. Install Shamiko module in Magisk
2. Enable Zygisk DenyList enforcement in Magisk settings
3. Add target apps to DenyList
4. Configure Shamiko whitelist (advanced)
5. Reboot device
```

**Configuration:**
```
Magisk → Settings → Zygisk → Enable
Magisk → Settings → Enforce DenyList → Enable
Magisk → Configure DenyList → Add target apps
```

#### Method 2: Play Integrity Fix

**Purpose**: Pass Google's integrity verification

```
1. Download Play Integrity Fix module
2. Install via Magisk
3. Configure device fingerprint
4. Test with YASNAC or similar apps
5. Adjust settings until DEVICE integrity passes
```

#### Method 3: Hide App List

**Purpose**: Prevent detection of installed Xposed modules

```
LSPosed → Settings → Enable "Hide LSPosed Manager"
Shamiko → Advanced → Hide package list
```

#### Method 4: Renaming & Repackaging

```
1. Use LSPosed's "Hide" feature
2. Rename Magisk Manager to innocuous name
3. Repackage LSPosed with custom package name
```

### Detection Matrix

| App Type | Shamiko | Play Integrity | Hide Modules | Success Rate |
|----------|---------|----------------|--------------|--------------|
| Basic Banking | ✅ | ❌ | ✅ | ~90% |
| Advanced Banking | ✅ | ✅ | ✅ | ~70% |
| Government Apps | ✅ | ✅ | ✅ | ~60% |
| Games (Anti-cheat) | ✅ | ✅ | ⚠️ | ~40% |

---

## 🔐 Security Implications

### Risks of Bypassing FLAG_SECURE

**User Risks:**
- Accidental exposure of sensitive information
- Potential malware screenshot capture
- Violation of app ToS leading to account suspension

**Developer Considerations:**
- FLAG_SECURE is not foolproof protection
- Should be combined with other security measures
- Consider server-side validation for critical operations

### Responsible Research

**Do:**
✅ Use on test devices only
✅ Respect intellectual property
✅ Report vulnerabilities responsibly
✅ Document findings for educational purposes

**Don't:**
❌ Use on production banking apps
❌ Share protected content
❌ Violate Terms of Service
❌ Distribute copyrighted material

---

## 🔧 Troubleshooting

### Common Issues

#### Issue 1: Module Not Working After Reboot

**Symptoms:** Screenshots still blocked

**Solutions:**
```
1. Verify LSPosed is active (check notification)
2. Confirm module is enabled in LSPosed
3. Check scope includes target app or System Framework
4. Try soft reboot: adb shell "su -c 'killall zygote'"
5. Clear app cache and data
6. Full reboot with cache wipe
```

#### Issue 2: App Crashes on Launch

**Symptoms:** Target app force closes immediately

**Possible Causes:**
- Root detection triggered
- Hook conflict with app's protections
- Module compatibility issue

**Solutions:**
```
1. Enable Shamiko + DenyList for the app
2. Try different module (DisableFlagSecure vs XPrivacyLua)
3. Check LSPosed logs for errors
4. Disable other Xposed modules temporarily
5. Test on different Android version
```

#### Issue 3: LSPosed Not Loading

**Symptoms:** No LSPosed UI, modules don't work

**Solutions:**
```
1. Verify Zygisk is enabled in Magisk
2. Reinstall LSPosed module
3. Check for Magisk updates
4. Ensure device is properly rooted
5. Try KernelSU as alternative to Magisk
```

#### Issue 4: Partial Bypass

**Symptoms:** Screenshots work but screen recording doesn't

**Solutions:**
```
1. Enable System UI in module scope
2. Grant additional permissions to screen recorder
3. Use ADB-based recording instead
4. Check Android version compatibility
```

### Debug Commands

```bash
# Check LSPosed status
adb shell "su -c 'ls -la /data/adb/modules/'"

# View LSPosed logs
adb logcat | grep LSPosed

# Check module scope
adb shell "su -c 'cat /data/adb/lspd/config/*'"

# Force reload framework
adb shell "su -c 'killall system_server'"
```

---

## 📊 Compatibility Matrix

| Android Version | LSPosed | DisableFlagSecure | Success Rate |
|-----------------|---------|-------------------|--------------|
| Android 14 | ✅ v1.9.2+ | ✅ Latest | 85% |
| Android 13 | ✅ v1.8.6+ | ✅ Latest | 90% |
| Android 12(L) | ✅ v1.8.0+ | ✅ Latest | 95% |
| Android 11 | ✅ v1.5.0+ | ✅ Latest | 95% |
| Android 10 | ✅ v1.4.0+ | ✅ Latest | 90% |
| Android 9 | ⚠️ Riru only | ✅ Latest | 80% |

---

## 🤝 Contributing

We welcome contributions to improve this research guide!

### How to Contribute

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/improvement`
3. **Document your changes**: Update relevant sections
4. **Test thoroughly**: Verify on multiple Android versions
5. **Submit Pull Request**: Include detailed description

### Areas for Contribution

- Updated module compatibility information
- Alternative bypass techniques
- Root detection evasion methods
- Troubleshooting solutions
- Translation to other languages

---

## 📚 Additional Resources

### Official Documentation
- [Android Window Manager Reference](https://developer.android.com/reference/android/view/WindowManager.LayoutParams)
- [LSPosed Framework Docs](https://github.com/LSPosed/LSPosed)
- [Magisk Documentation](https://topjohnwu.github.io/Magisk/)

### Community Resources
- [XDA Developers Forum](https://forum.xda-developers.com/)
- [r/Android on Reddit](https://reddit.com/r/android)
- [Android Security Research Papers](https://www.android.com/security-center/)

---

## 📜 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, subject to the following conditions:

[Full MIT License text...]
```

---

## 🙏 Acknowledgments

- **LSPosed Team**: For maintaining the hooking framework
- **Veeti**: Original DisableFlagSecure module author
- **Magisk Community**: For root solution and modules
- **Security Researchers**: For responsible disclosure practices

---

## 📞 Contact & Support

**For Security Vulnerabilities**: Please report responsibly to device manufacturers or app developers before public disclosure.

**For Project Issues**: Open an issue on the GitHub repository with:
- Device model and Android version
- LSPosed and module versions
- Detailed steps to reproduce
- Relevant log output

---

**Last Updated**: December 2025  
**Document Version**: 2.0  
**Status**: Active Maintenance
