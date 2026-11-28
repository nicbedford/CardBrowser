# EMV Card Browser

[![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.0+-512bd4?style=flat-square&logo=.net)](https://dotnet.microsoft.com/download/dotnet-framework)
[![Windows](https://img.shields.io/badge/Windows-Vista%2B-0078d4?style=flat-square&logo=windows)](https://www.microsoft.com/en-us/windows)
[![C#](https://img.shields.io/badge/Language-C%23-239120?style=flat-square&logo=csharp)](https://en.wikipedia.org/wiki/C_Sharp_(programming_language))

A Windows utility to query and view the contents of EMV (Chip & PIN) smart cards using PC/SC card readers.

## 🎯 Overview

EMV Card Browser is a desktop application that allows you to read and inspect the data stored on your EMV credit and debit cards. It provides detailed information about card metadata, cryptographic certificates, and transaction history—all without transmitting any data externally.

![EMV Card Browser Application](EmvCardBrowser.png)

**Key features:**
- Full EMV specification compliance (ISO 7816 and EMVCo standards)
- Support for all PC/SC compliant card readers
- Cross-platform Windows compatibility (32-bit and 64-bit)
- Detailed TLV (Tag-Length-Value) data parsing
- XML export of card data for archival and analysis

## 🏗️ Architecture

The project is organized into two main components:

### **PCSC Library**
A robust .NET interop assembly that wraps the Microsoft PC/SC smartcard APIs:
- Correct P/Invoke declarations for both 32-bit and 64-bit Windows
- Proper `IntPtr` handling (not `Int`) for x64 compatibility
- Full PC/SC reader communication protocol implementation

### **CardBrowser Application**
A WinForms desktop application featuring:
- Interactive card reader discovery and connection
- EMV protocol state machine implementation
- TLV parser with descriptions from the EMV specification
- XML serialization of card data structures
- Self-updating capability with integrated version checking

## 📋 Requirements

- **Windows Vista or later** (32-bit or 64-bit)
- **PC/SC compliant card reader**
- **.NET Framework 4.0+**

## 🚀 Getting Started

### Installation

Download the latest installer from [Releases](../../releases) and run the MSI package. The installer will:
- Register the PCSC interop assembly
- Install the CardBrowser application
- Create Start Menu shortcuts
- Configure automatic updates

### Usage

1. Insert your EMV card into a connected PC/SC card reader
2. Launch EMV Card Browser
3. The application will auto-detect your card reader and attempt to establish a connection
4. Card data will be parsed and displayed in an interactive tree view
5. Click **Export** to save card data as XML for further analysis

## 🔍 Data Exploration

The TLV tree view presents card data hierarchically:

```
FCI Template (6F)
├── Dedicated File Name (84) → A0000000041010 (Mastercard)
└── FCI Proprietary Template (A5)
    ├── Application Label (50) → MASTERCARD
    └── Application Priority (87) → 00
```

Each node includes:
- **Tag**: Hexadecimal tag identifier
- **Length**: Data length in bytes
- **Value**: Hexadecimal representation
- **Description**: Human-readable interpretation from EMV specs

## 💾 Export Format

Card data can be exported to XML for integration with other systems:

```xml
<tlv tag="6F" length="21" value="840E315041592E5359532E4444463031A503880101" 
     description="FCI Template">
  <tlv tag="84" length="14" value="315041592E5359532E4444463031" 
       description="Dedicated File (DF) Name" />
  <tlv tag="A5" length="3" value="880101" 
       description="FCI Proprietary Template">
    <tlv tag="88" length="1" value="01" 
         description="Short File Identifier (SFI)" />
  </tlv>
</tlv>
```

## 🛠️ Development

### Building from Source

```bash
# Clone the repository
git clone https://github.com/nicbedford/CardBrowser.git
cd CardBrowser

# Open in Visual Studio
start CardBrowser.sln

# Build solution (Debug or Release)
msbuild CardBrowser.sln /p:Configuration=Release
```

### Project Structure

```
CardBrowser/
├── CardBrowser/           # WinForms application
│   ├── MainForm.cs        # Primary UI and card interaction
│   ├── ApplicationFileLocator.cs
│   ├── SelfUpdater.cs
│   └── Resources/
├── PCSC/                  # PC/SC interop library
│   └── [P/Invoke declarations and PC/SC protocol]
├── InstallCardBrowser/    # WIX installer project
└── Resources/             # Shared resources
```

### Dependencies

- **Microsoft.NET Framework 4.0+**
- **WiX Toolset** (for building installer)

## 📚 Technical Details

### PC/SC Interop

The PCSC library correctly implements:
- `SCardEstablishContext()` for context initialization
- `SCardListReaders()` for reader enumeration
- `SCardConnect()` with proper card protocol negotiation
- `SCardTransmit()` for APDU command transmission
- Full SCARD error code handling

### EMV Protocol Implementation

The CardBrowser correctly implements:
- Application Selection via PSE (Payment System Environment)
- GET RESPONSE commands for extended data retrieval
- READ RECORD operations for transaction history
- TLV parsing with proper BER encoding support
- Support for both contact and contactless EMV cards (via reader)

## ⚠️ Legal & Security

This tool is intended for **legitimate purposes only**:
- Security research and education
- Personal card audit and verification
- EMV specification testing and validation

**Important:** 
- Do not use to extract card data for fraudulent purposes
- Respect applicable laws regarding smartcard access in your jurisdiction
- Card data exported by this tool remains under your responsibility
- The application does not transmit data or connect to external services