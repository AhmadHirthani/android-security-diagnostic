Project Name

Android Security Diagnostic Toolkit (ASDT)

Project Objective

Develop a standalone Android application that evaluates the security posture of an Android device and identifies indicators that commonly cause banking, payment, government, and enterprise applications to reject device access.

The application is intended for security diagnostics, compliance verification, and troubleshooting.

The application shall not bypass security controls and shall not modify device security settings.

Technical Stack
Language
Kotlin
Minimum SDK
API 26 (Android 8.0)
Target SDK
Latest Stable Android SDK
Architecture
MVVM
Dependency Injection
Hilt
UI Framework
Jetpack Compose
Navigation
Compose Navigation
Async Operations
Kotlin Coroutines
Serialization
Kotlinx Serialization
Package Structure
com.security.diagnostic

├── ui
│   ├── dashboard
│   ├── details
│   ├── settings
│   └── export
│
├── checks
│   ├── root
│   ├── magisk
│   ├── xposed
│   ├── frida
│   ├── emulator
│   ├── integrity
│   ├── bootloader
│   ├── developer
│   └── selinux
│
├── domain
│
├── data
│
├── reporting
│
└── export
Security Checks
Root Detection Module

Checks:

su binary
Superuser.apk
writable system partition
root management apps
dangerous system properties
test-keys

Output:

{
  "status":"FAIL",
  "reason":"su binary detected"
}
Magisk Detection Module

Checks:

Magisk package
Magisk files
Magisk mounts
Zygisk traces
Shamiko traces

Output:

{
  "status":"FAIL",
  "reason":"Magisk detected"
}
Xposed Detection Module

Checks:

XposedBridge
LSPosed
EdXposed
Hooked classes
Frida Detection Module

Checks:

frida-server process
suspicious TCP ports
loaded libraries
injected agents
Emulator Detection Module

Checks:

Build fingerprint
Hardware properties
Emulator files
QEMU indicators
Debug Detection Module

Checks:

USB Debugging
Debuggable flag
TracerPid
JDWP
Bootloader Detection Module

Checks:

OEM Unlock state
Bootloader state
Verified Boot status
SELinux Module

Checks:

Enforcing
Permissive
Disabled
Play Integrity Module

Checks:

MEETS_BASIC_INTEGRITY
MEETS_DEVICE_INTEGRITY
MEETS_STRONG_INTEGRITY

Store full token response.

Risk Scoring System

Every failed test contributes to a risk score.

Example:

Check	Score
Root	40
Magisk	40
Xposed	30
Frida	30
Emulator	25
Debugging	10
Developer Options	5

Final score:

0-20     Secure
21-50    Medium Risk
51-80    High Risk
81-100   Critical Risk
User Interface
Dashboard Screen

Displays:

Security Score: 92/100

CRITICAL RISK

Cards:

Root
Magisk
Xposed
Frida
Emulator
Debugging
Integrity
Detailed Report Screen

Displays:

Check Name
Status
Reason
Technical Details
Timestamp
Export Screen

Supported formats:

JSON
TXT
PDF
Report JSON Schema
{
  "timestamp":"",
  "device":{
    "manufacturer":"",
    "model":"",
    "android_version":""
  },
  "results":[
    {
      "check":"Root",
      "status":"PASS",
      "details":""
    }
  ],
  "risk_score":0,
  "risk_level":"Secure"
}
Logging Requirements

Application shall log:

Check start
Check end
Execution time
Exceptions

Log level:

DEBUG
INFO
ERROR
Offline Operation

All checks shall work offline except:

Play Integrity
Performance Requirements
Startup < 2 seconds
Full scan < 10 seconds
Memory < 200 MB
Testing Requirements

Unit tests:

> 80% coverage

Test:

Rooted device
Non-rooted device
Emulator
Physical device
Magisk device
Developer mode enabled
Deliverables

The generated project must include:

Complete Android Studio project.
Buildable Gradle configuration.
Material 3 UI.
Hilt configuration.
Unit tests.
Documentation.
Sample exported report.
APK build instructions.
