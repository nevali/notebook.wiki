# Security Tokens

## Glossary

### CAC: [Common Access Card](https://en.wikipedia.org/wiki/Common_Access_Card)

CACs are smartcards issued by the US Department of Defence to personnel (including civilian staff and contractors, as well as related agencies) as the primary form of DoD identification — both visual and electronic. Electronically, CAC cards conform to the PIV specifications.

### CCID: [Chip Card Interface Device](https://en.wikipedia.org/wiki/CCID_(protocol))

CCID is a USB protocol for accessing cryptographic tokens. Most modern operating systems have support for CCID devices.

CCID specifies the reader interface: other specifications define how the token itself responds to different commands — i.e., which applications it supports and what data formats it uses. Standalone USB tokens such as YubiKeys implement both CCID and the token protocols together in a single device, which from the perspective of the host appears to be a reader with a card permanently inserted.

[OpenSC](https://github.com/OpenSC/OpenSC/wiki) includes a CCID reader driver (i.e., OpenSC should work with any CCID-compliant reader) but also includes [drivers for a number of non-CCID readers](https://github.com/OpenSC/OpenSC/wiki/Smart-card-readers-%28Linux-and-Mac-OS-X%29).

### EM4200: [RFID ICs](https://www.emmicroelectronic.com/sites/default/files/products/datasheets/em4200_ds.pdf)

The Marin EM4200 is a CMOS integrated circuit for near-field identification at 100–150 kHz often integrated into hybrid smartcards and used for simple swipe-to-access applications, as similar contactless applications such as pet identification. The chip always responds with the same 128-bit burned-in unique ID when activated.

The EM4200 replaces the functionally-equivalent EM4100/4102 and EM4005/4105.

### FIDO U2F

### FIDO2

### ISO/IEC 7816

### ISO/IEC 14443

ISO/IEC 14443 defines how contactless smartcards function electronically.

### MIFARE: Contactless ICs

From Wikipedia:

> MIFARE is the NXP Semiconductors-owned trademark of a series of integrated circuit (IC) chips used in contactless smart cards and proximity cards.
>
> The brand name covers proprietary solutions based upon various levels of the ISO/IEC 14443 Type A 13.56 MHz contactless smart card standard. It uses AES and DES/Triple-DES encryption standards, as well as an older proprietary encryption algorithm, Crypto-1. According to NXP, 10 billion of their smart card chips and over 150 million reader modules have been sold.[1] MIFARE is owned by NXP Semiconductors, which was spun off from Philips Electronics in 2006.

### PIV: [FIPS 201 Personal Identity Verification](https://csrc.nist.gov/Projects/PIV/PIV-Standards-and-Supporting-Documentation)

PIV defines 

Because the US DoD's CAC cards conform to the PIV specification, and because the US DoD is such a large technology customer, support for PIV cards is widespread across modern operating systems (macOS, Linux, Windows).

OpenSC includes both a card driver for PIV-compliant tokens (enabling access via PKCS#11) and a PKCS#15 driver (emulating the PKCS#15 structures on any PIV-compliant card).

### PKCS#11: Cryptoki

PKCS#11, also known as _Cryptoki_ ("Cryptographic Token Interface") defines an API for accessing certificates and keys on cryptographic tokens. It does not define what form those tokens must take (e.g., software-only, security enclave, smartcard, USB dongle, etc.). Instead, each vendor provides per-platform PKCS#11 drivers, known as modules, which are responsible for translating between the PKCS#11 API calls made an application and the token itself.

There is no standardised mechanism for applications to perform driver discovery, but there are readily-available glue layers such as [p11-kit](https://p11-glue.github.io/p11-glue/p11-kit.html) which take on this role.

[OpenSC](https://github.com/OpenSC/OpenSC/wiki) includes a PKCS#11 module (as well as [pkcs15-tool](https://htmlpreview.github.io/?https://github.com/OpenSC/OpenSC/blob/master/doc/tools/tools.html#pkcs11-tool) which allows any OpenSC-supported reader/token combination to be accessed by PKCS#11 applications.

### PKCS#15

PKCS#15 defines a _data model_ and encoding details for certificates and keys stored on cryptographic tokens (again, without specifying what form those tokens might take).

OpenSC includes [`pkcs15-init`](https://htmlpreview.github.io/?https://github.com/OpenSC/OpenSC/blob/master/doc/tools/tools.html#pkcs15-init),  [`pkcs15-tool`](https://htmlpreview.github.io/?https://github.com/OpenSC/OpenSC/blob/master/doc/tools/tools.html#pkcs15-tool), and so on. These tools use OpenSC's PKCS#15 _drivers_, which interface with a card or token in order to present a PKCS#15-compliant interface, which may range from simply marshalling and unmarshalling PDUs, or by emulating the presence of the PKCS#15 data structures.


### Slots (card reader)

### Slots (PKCS#11)

Slots are the logical partitions in the cryptographic device. In case of HSMs, there could be hundreds or more slots are available while in the case of smart cards, there could be only one slot available.

### Session

Once a token is present in the slot then the application opens a session (logical connection) with the token. Once the session is in place, the application can perform different cryptographic operations with the token e.g. application can use the session object to generate asymmetric key pair, produce signature with the private key present inside the token and so on. When the application is done with the cryptographic operations then it can close the session with the token.

### Token

Token is a device where application stores the cryptographic objects and also perform cryptographic operations. In the case of smart cards, you can think of slot as a smart card reader while the smart card inserted inside the reader is the token. In case of HSMs, you cannot visualize the slot and token relationship just like you did in case of reader and the smart card. when a slot is initialized in HSM then the token is present in the slot.

### Mechanism

In PKCS#11 terminology, cryptographic algorithms are called mechanisms e.g. RSA, AES and SHA256 cryptographic algorithms are called mechanisms.

### Further information

* ⚠️ http://www.pkiglobe.org/pkcs11_terminology.html
* https://developers.yubico.com/yubico-piv-tool/Actions/read_write_objects.html

## Applications

Tokens can support multiple distinct applications, for example:

* [FIPS 201: Personal Identity Verification](https://en.wikipedia.org/wiki/FIPS_201)(PIV)
* OpenPGP
* OATH
* FIDO U2F and FIDO2
* HID-based OTP

### [FIPS 201: Personal Identity Verification of Federal Employees and Contractors](https://csrc.nist.gov/Projects/PIV/PIV-Standards-and-Supporting-Documentation) (PIV)

* [FIPS 201 Documentation overview](https://csrc.nist.gov/Projects/PIV/PIV-Standards-and-Supporting-Documentation)
* [FIPS 201-3](https://csrc.nist.gov/publications/detail/fips/201/3/final)

#### PIN, PUK, Management Key

https://docs.yubico.com/yesdk/users-manual/application-piv/pin-puk-mgmt-key.html

#### Authentication

#### Digital Signature

#### Key Management

#### Card Authentication

#### Retired key management

#### Other objects

#### Slot list

| Slot ID | PIV OID                    | PIV ID   | Name                               | Description                                                                                       |
|---------|----------------------------|----------|------------------------------------|---------------------------------------------------------------------------------------------------|
|         | 2.16.840.1.101.3.7.2.96.80 |          | PIV Discovery                      |
|         | 2.16.840.1.101.3.7.2.144.0 |          | Security Object                    |
| 80      |                            |          | PIN                                | Non-standard                                                                                      |
| 81      |                            |          | PUK                                | Non-standard                                                                                      |
| 82      | 2.16.840.1.101.3.7.2.16.1  | 0x5fc10d | Retired 1                          | Used to store a "retired" private key (i.e., an old key which may be required to decrypt but is no longer used day-to-day) |
| 83      | 2.16.840.1.101.3.7.2.16.2  | 0x5fc10e | Retired 2                          | |
| 84      | 2.16.840.1.101.3.7.2.16.3  | 0x5fc10f | Retired 3                          | |
| 85      | 2.16.840.1.101.3.7.2.16.4  | 0x5fc110 | Retired 4                          | |
| 86      | 2.16.840.1.101.3.7.2.16.5  | 0x5fc111 | Retired 5                          | |
| 87      | 2.16.840.1.101.3.7.2.16.6  | 0x5fc112 | Retired 6                          | |
| 88      | 2.16.840.1.101.3.7.2.16.7  | 0x5fc113 | Retired 7                          | |
| 89      | 2.16.840.1.101.3.7.2.16.8  | 0x5fc114 | Retired 8                          | |
| 8a      | 2.16.840.1.101.3.7.2.16.9  | 0x5fc115 | Retired 9                          | |
| 8b      | 2.16.840.1.101.3.7.2.16.10 | 0x5fc116 | Retired 10                         | |
| 8c      | 2.16.840.1.101.3.7.2.16.11 | 0x5fc117 | Retired 11                         | |
| 8d      | 2.16.840.1.101.3.7.2.16.12 | 0x5fc118 | Retired 12                         | |
| 8e      | 2.16.840.1.101.3.7.2.16.13 | 0x5fc119 | Retired 13                         | |
| 8f      | 2.16.840.1.101.3.7.2.16.14 | 0x5fc11a | Retired 14                         | |
| 90      | 2.16.840.1.101.3.7.2.16.15 | 0x5fc11b | Retired 15                         | |
| 91      | 2.16.840.1.101.3.7.2.16.16 | 0x5fc11c | Retired 16                         | |
| 92      | 2.16.840.1.101.3.7.2.16.17 | 0x5fc11d | Retired 17                         | |
| 93      | 2.16.840.1.101.3.7.2.16.18 | 0x5fc11e | Retired 18                         | |
| 94      | 2.16.840.1.101.3.7.2.16.19 | 0x5fc11f | Retired 19                         | |
| 95      | 2.16.840.1.101.3.7.2.16.20 | 0x5fc120 | Retired 20                         | |
| 96-99   |                            |          | Reserved                           | |
| 9a      | 2.16.840.1.101.3.7.2.1.1   | 0x5fc105 | PIV Authentication                 | This certificate and its associated private key is used to authenticate the card and the cardholder. This slot is used for things like system login. The end user PIN is required to perform any private key operations. Once the PIN has been provided successfully, multiple private key operations may be performed without additional cardholder consent. |
| 9b      |                            |          | Management                         | Symmetric (3DES) key, no certificate |
| 9c      | 2.16.840.1.101.3.7.2.1.0   | 0x5fc10a | Digital Signature (FIPS 201 3.2.1) | This certificate and its associated private key is used for digital signatures for the purpose of document signing,  or signing files and executables. The end user PIN is required to perform any private key operations. The PIN must be submitted every time immediately before a sign operation, to ensure cardholder participation for every digital signature generated.  |
| 9d      | 2.16.840.1.101.3.7.2.1.2   | 0x5fc10b | Key management (FIPS 201 3.2.2)    | This certificate and its associated private key is used for encryption for the purpose of confidentiality. This slot is used for things like encrypting e-mails or files. The end user PIN is required to perform any private key operations. Once the PIN has been provided successfully, multiple private key operations may be performed without additional cardholder consent. |
| 9e      | 2.16.840.1.101.3.7.2.5.0   | 0x5fc101 | Card authentication                | This certificate and its associated private key is used to support additional physical access applications, such as providing physical access to buildings via PIV-enabled door locks. The end user PIN is NOT required to perform private key operations for this slot. |
| f9      |                            |          | Attestation                        | Non-standard |


* [PIV slots](https://docs.yubico.com/yesdk/users-manual/application-piv/slots.html)


### OpenPGP

#### Check GnuPG smartcard status

```bash
gpg --card-status
```

```bash
# Accessing the card
gpg --card-edit
```


## Software support
### Open source
#### OpenSC
#### [Redwax](https://source.redwax.eu/projects/RT/repos/redwax-tool/browse)
#### GnuTLS & p11-kit
#### Other PKCS#11 clients

### macOS

#### [Built-in support](https://support.apple.com/de-de/guide/deployment/dep7b2ede1e3/1/web/1.0)

```bash
# List available token drivers
pluginkit -m -p com.apple.ctk-tokens

# List available readers and drivers
system_profiler SPSmartCardsDataType

# List hardware tokens visible to the security subsystem
security list-smartcards

# List disabled tokens
security smartcards token -l

# print public key hashes of paired and unpaired identities on inserted card(s)
sc_auth identities
```


#### Login pairing

#### PKINIT & Kerberos

#### See also

* [SmartCardServices(7)](x-man-page://SmartCardServices)
* [sc_auth(8)](x-man-page://sc_auth)

### Linux

### Windows

#### Active Directory

## Software tokens

### SoftHSM

## Hardware

### Stand-alone tokens

#### YubiCo YubiKey series

| Product              | USB | NFC | PIV | OpenPGP | FIDO U2F | FIDO2 | Yubico OTP | OATH HOTP | OATH TOTP | Biometrics | FIPS 140-2 |
|----------------------|:---:|:---:|:---:|:-------:|:--------:|:-----:|:----------:|:---------:|:---------:|:----------:|:----------:|
| YubiKey 5            |     |     |     |         |          |       |            |           |           |            |            |
| YubiHSM              |     |     |     |         |          |       |            |           |           |            |            |
| YubiKey Bio          |     |     |     |         |          |       |            |           |           | X          |            |
| Security Key         |     |     |     |         | X        |       |            |           |           |            |            |
| YubiKey 5 NFC FIPS   | A   | X   | X   | X       | X        | X     | X          | X         | X         |            | X          |
| YubiKey 5C NFC FIPS  | C   | X   | X   | X       | X        | X     | X          | X         | X         |            | X          |
| YubiKey 5Ci NFC FIPS | C+L | X   | X   | X       | X        | X     | X          | X         | X         |            | X          |
| YubiKey 5C FIPS      | C   |     | X   | X       | X        | X     | X          | X         | X         |            | X          |
| YubiKey 5 Nano FIPS  | A   |     | X   | X       | X        | X     | X          | X         | X         |            | X          |
| YubiKey 5C Nano FIPS | C   |     | X   | X       | X        | X     | X          | X         | X         |            | X          |

USB: A = USB type A, C = USB type C, L = Apple Lightning

##### Utilities

###### macOS

[YubiKey Manager](https://www.yubico.com/support/download/yubikey-manager/) can be installed directly or via Homebrew:—

```bash
brew tap homebrew/cask-drivers
brew install yubico-piv-tool yubico-yubikey-manager yubico-yubikey-piv-manager yubico-authenticator
```

ℹ️ Ensure `/Applications/YubiKey Manager.app/Contents/MacOS` is in `$PATH` for `ykman`

##### [Verifying a YubiKey](https://www.yubico.com/genuine/)

The [Yubico verification service](https://www.yubico.com/genuine/) uses U2F to
verify the factory-supplied attestation certificate which—i.e., it confirms that
the token has a certificate signed by Yubico's CA.

##### Configuration

On Yubikeys that support multiple applications, each application can be enabled
or disabled independently of one another, and (on NFC tokens) can be enabled or
disabled separately for use via USB and NFC via `ykman config usb` and
`ykman config nfc`:

```
Usage: ykman config usb [OPTIONS]

  Enable or disable applications over USB.

Options:
  -f, --force                     Confirm the action without prompting.
  -e, --enable [OTP|U2F|FIDO2|OATH|PIV|OPENPGP|HSMAUTH]
                                  Enable applications.
  -d, --disable [OTP|U2F|FIDO2|OATH|PIV|OPENPGP|HSMAUTH]
                                  Disable applications.
  -l, --list                      List enabled applications.
  -a, --enable-all                Enable all applications.
  -L, --lock-code HEX             Current application configuration lock code.
  --touch-eject                   When set, the button toggles the state of the smartcard between ejected and inserted. (CCID only).
  --no-touch-eject                Disable touch eject (CCID only).
  --autoeject-timeout SECONDS     When set, the smartcard will automatically eject after the given time. Implies --touch-eject.
  --chalresp-timeout SECONDS      Sets the timeout when waiting for touch for challenge-response in the OTP application.
  -h, --help                      Show this message and exit.
```

```bash
# List applications enabled for USB access
ykman config usb --list
# List applications enabled for NFC access
ykman config nfc --list
# Disable all applications via the NFC interface
ykman config nfc --disable-all
# Enable PIV via the USB interface
ykman config usb --enable PIV
```

The configuration can be protected by a 16-byte lock code (which must be
specified as 32 hex digits), to prevent unauthorised changes:

```
Usage: ykman config set-lock-code [OPTIONS]

  Set or change the configuration lock code.

  A lock code may be used to protect the application configuration. The lock code must be a 32 characters (16 bytes) hex value.

Options:
  -f, --force              Confirm the action without prompting.
  -l, --lock-code HEX      Current lock code.
  -n, --new-lock-code HEX  New lock code. Conflicts with --generate.
  -c, --clear              Clear the lock code.
  -g, --generate           Generate a random lock code. Conflicts with --new-lock-code.
  -h, --help               Show this message and exit.
```

##### PIV

[Introduction to PIV on the YubiKey](https://developers.yubico.com/yubico-piv-tool/YubiKey_PIV_introduction.html)

* Early versions of YubiKeys supported only the 5 PIV mandatory slots (9a, 9b, 9c, 9d, 9e)
* From version 4.x onwards, the full 25 PIV slots are supported (adds 82-95 for storage of retired keys/certificates)
* From version 4.3 onwards, PIV slot f9 (attestation; non-standard) was added
* From version 5.3 onwards, PIV slots 80 (PIN; non-standard) and 81 (PUK; non-standard) were added
* YubiKeys overload the meaning of certain objects such as "Printed Information"  for internal book-keeping purposes

```bash
# Check status
yubico-piv-tool -astatus

# Generate a new AES256 management key, require touch and PIN for use
ykman piv access change-management-key -a AES256 -p -t -P 123456

# Reset the PIN (prompts for new PIN)
ykman piv access change-pin -P 123456

# Reset the PUK (prompts for new PUK)
ykman piv access change-puk -P 12345678
```

##### OpenPGP

https://github.com/drduh/YubiKey-Guide


##### FIDO2

https://www.yubico.com/authentication-standards/fido2/

##### [PKCS#11 via YKCS11](https://developers.yubico.com/yubico-piv-tool/YKCS11/)

YKCS11 is a PKCS#11 module that allows external applications to communicate with
the PIV application running on a YubiKey.

For p11-kit, create /opt/homebrew/etc/pkcs11/modules/ykcs11.module:

```
module: /opt/homebrew/lib/libykcs11.dylib
managed: yes
trust-policy: yes
log-calls: no
```

Other PKCS#11 applications, such as Firefox, may need to be configured
(Preferences > Security > Security Devices) to load `libykcs11.dylib`
directly.

### Card Readers

#### [uTrust 2007R](https://www.smartcardfocus.com/shop/ilp/id~667/utrust-2700r-with-stand/p/index.shtml)

CCID-compliant USB type-A contact reader

#### [uTrust 4711 F](https://www.smartcardfocus.com/shop/ilp/id~837/utrust-4711f/p/index.shtml)

CCID-compliant USB contact and contactless reader supporting the following:

* 5V, 3V, and 1.8V, ISO/IEC 7816 Class A/B/C
* 13.56 MHz contactless
* NFC

### Smartcards

#### [Gemalto IDPrime MD 830 B + EM4200 + MIFARE 4K](https://www.smartcardfocus.com/shop/ilp/id~928/gemalto-idprime-md-830-b-em4200-mifare-4k/p/index.shtml)

Hybrid card supporting the following:

* ISO 7816 contact interface
* EM4200 RFID interface
* MIFARE Classic 4K NFC (13.56MHz) interface
