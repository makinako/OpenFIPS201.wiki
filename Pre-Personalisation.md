To maintain a high level of flexibility, OpenFIPS201 deliberately does not define any data objects or key references. Instead, it provides a simple pre-personalisation command so these can be defined by your card/application management system.

Of course if you want your applet to be PIV-compliant, you must have a pre-defined set of data objects and keys from NIST SP800-73-4, so a script has been provided below that defines all mandatory and optional PIV objects. 

If this is all you need, [[click here to go to the script|Pre-Personalisation#default-pre-personalisation-script]].

## Pre-Personalisation Command

To make integration simple, the PIV 'PUT DATA' APDU is used for pre-personalisation, with the following changes:

* The command will only work under a Secure Channel Protocol session with the CENC and CMAC options set
* The P1/P2 value must be set to 3F00 instead of 3FFF used by the normal PUT DATA command.
* The data content must conform to the basic ASN.1 structure defined below and encoded with BER-TLV.

### ASN.1 Format

```asn.1
OpenFIPS201-PUT-DATA-Schema DEFINITIONS IMPLICIT TAGS ::= 
BEGIN
  Operation ::= ENUMERATED {
	undefine	(0),
	dataObject	(1),
	key			(2)
  }
  KeyRole ::= ENUMERATED {
	undefined		(0),
	admin			(1),
	authInternal	(2),
	authExternal	(4),
	generateOnly	(8)
  }
  AccessMode ::= ENUMERATED {
	never		(0),
	pin			(1),
	pinAlways	(2),
	scp			(16),
	always		(127)
  }

  Command ::= SEQUENCE {
	operation	[10] Operation,
	id		[11] INTEGER (0..255),
	modeContact	[12] AccessMode,
	modeContactless	[13] AccessMode,
	keyMechanism	[14] INTEGER (0..127) OPTIONAL,
	keyRole		[15] KeyRole OPTIONAL
  }
END
```

### Example Command - Create Data Object
The following shows an example of the BER-TLV generated payload, which creates the CARD CAPABILITY CONTAINER data object (Tag 5FC107):

```
30 0C		# ASN.1 Sequence and Length
    8A 01 01	# Operation (Set to 'dataObject' = 01h)
    8B 01 07	# Identifier (The common 5FC1 values are ignored)
    8C 01 7F	# Mode Contact (Set to 'always' = 127)
    8D 01 7F	# Mode Contactless (Set to 'always' = 127)
```

And the PUT DATA command APDU (ignoring SCPxx encryption and mac'ing) looks like:

    00DB3F00300C8A01018B01078C017F8D017F

### Example Command - Create Key

The following shows an example of the same command being used to create a key (in this case, the 9B administrative key):

```
30 12		# ASN.1 Sequence and Length
    8A 01 02	# Operation (Set to 'key' = 02h)
    8B 01 9B	# Identifier
    8C 01 7F	# Mode Contact (Set to 'always' = 127)
    8D 01 00	# Mode Contactless (Set to 'never' = 0)
    8E 01 03	# Mechanism (Set to TDEA 3KEY = 3)
    8F 01 03	# Role (Set to authInternal + admin = 03)
```

And the PUT DATA command APDU (ignoring SCPxx encryption and mac'ing) looks like:

    00DB3F001430128A01028B019B8C017F8D01008E01038F0103

## Default Pre-Personalisation Script

The script below configures the filesystem to conform to the NIST PIV default filesystem. 

*NOTE: To execute the script below, convert it to your favourite script format. Remember, you must be authenticated to a GlobalPlatform Secure Channel (SCPxx) session with encryption and data integrity (CENC+CMAC) enabled, or OpenFIPS201 will reject the commands.*

```
# ADD DATA OBJECT - 5FC107 - Card Capability Container
00DB3F000E300C8A01018B01078C017F8D0100

# ADD DATA OBJECT - 5FC102 - Card Holder Unique IDentifier (CHUID)
00DB3F000E300C8A01018B01028C017F8D017F

# ADD DATA OBJECT - 5FC105 - X509 Certificate for PIV Authentication 
00DB3F000E300C8A01018B01058C017F8D0100

# ADD DATA OBJECT - 5FC103 - Cardholder Fingerprints
00DB3F000E300C8A01018B01038C01018D0100

# ADD DATA OBJECT - 5FC106 - Security Object
00DB3F000E300C8A01018B01068C017F8D0100

# ADD DATA OBJECT - 5FC108 - Cardholder Facial Image
00DB3F000E300C8A01018B01088C01018D0100

# ADD DATA OBJECT - 5FC101 - X509 Certificate for Card Authentication
00DB3F000E300C8A01018B01018C017F8D017F

# ADD DATA OBJECT - 5FC10A - X509 Certificate for Digital Signature
00DB3F000E300C8A01018B010A8C017F8D0100

# ADD DATA OBJECT - 5FC10B - X509 Certificate for Key Management
00DB3F000E300C8A01018B010B8C017F8D0100

# ADD DATA OBJECT - 5FC109 - Printed Information
00DB3F000E300C8A01018B01098C01018D0100

# ADD DATA OBJECT - 7E - Discovery Object
00DB3F000E300C8A01018B017E8C017F8D017F

# ADD DATA OBJECT - 5FC10C - Key History Object
00DB3F000E300C8A01018B010C8C017F8D0100

# ADD DATA OBJECT - 5FC10D - Retired X509 Certificate for Key Management 1
00DB3F000E300C8A01018B010D8C017F8D0100

# ADD DATA OBJECT - 5FC10E - Retired X509 Certificate for Key Management 2
00DB3F000E300C8A01018B010E8C017F8D0100

# ADD DATA OBJECT - 5FC10F - Retired X509 Certificate for Key Management 3
00DB3F000E300C8A01018B010F8C017F8D0100

# ADD DATA OBJECT - 5FC110 - Retired X509 Certificate for Key Management 4
00DB3F000E300C8A01018B01108C017F8D0100

# ADD DATA OBJECT - 5FC111 - Retired X509 Certificate for Key Management 5
00DB3F000E300C8A01018B01118C017F8D0100

# ADD DATA OBJECT - 5FC112 - Retired X509 Certificate for Key Management 6
00DB3F000E300C8A01018B01128C017F8D0100

# ADD DATA OBJECT - 5FC113 - Retired X509 Certificate for Key Management 7
00DB3F000E300C8A01018B01138C017F8D0100

# ADD DATA OBJECT - 5FC114 - Retired X509 Certificate for Key Management 8
00DB3F000E300C8A01018B01148C017F8D0100

# ADD DATA OBJECT - 5FC115 - Retired X509 Certificate for Key Management 9
00DB3F000E300C8A01018B01158C017F8D0100

# ADD DATA OBJECT - 5FC116 - Retired X509 Certificate for Key Management 10
00DB3F000E300C8A01018B01168C017F8D0100

# ADD DATA OBJECT - 5FC117 - Retired X509 Certificate for Key Management 11
00DB3F000E300C8A01018B01178C017F8D0100

# ADD DATA OBJECT - 5FC118 - Retired X509 Certificate for Key Management 12
00DB3F000E300C8A01018B01188C017F8D0100

# ADD DATA OBJECT - 5FC119 - Retired X509 Certificate for Key Management 13
00DB3F000E300C8A01018B01198C017F8D0100

# ADD DATA OBJECT - 5FC11A - Retired X509 Certificate for Key Management 14
00DB3F000E300C8A01018B011A8C017F8D0100

# ADD DATA OBJECT - 5FC11B - Retired X509 Certificate for Key Management 15
00DB3F000E300C8A01018B011B8C017F8D0100

# ADD DATA OBJECT - 5FC11C - Retired X509 Certificate for Key Management 16
00DB3F000E300C8A01018B011C8C017F8D0100

# ADD DATA OBJECT - 5FC11D - Retired X509 Certificate for Key Management 17
00DB3F000E300C8A01018B011D8C017F8D0100

# ADD DATA OBJECT - 5FC11E - Retired X509 Certificate for Key Management 18
00DB3F000E300C8A01018B011E8C017F8D0100

# ADD DATA OBJECT - 5FC11F - Retired X509 Certificate for Key Management 19
00DB3F000E300C8A01018B011F8C017F8D0100

# ADD DATA OBJECT - 5FC120 - Retired X509 Certificate for Key Management 20
00DB3F000E300C8A01018B01208C017F8D0100

# ADD DATA OBJECT - 5FC121 - Cardholder Iris Images
00DB3F000E300C8A01018B01218C01018D0100

# ADD DATA OBJECT - 7F61 - Biometric Information Templates Group Template
00DB3F000E300C8A01018B01618C017F8D017F

# ADD KEY - 9A - PIV Authentication Key (RSA2048)
00DB3F001430128A01028B019A8C01018D01008E01078F0104

# ADD KEY - 9B - Application Administration Key (TDEA3KEY)
00DB3F001430128A01028B019B8C017F8D01008E01038F0103

# ADD KEY - 9B - Application Administration Key (AES128)
00DB3F001430128A01028B019B8C017F8D01008E01088F0103

# ADD KEY - 9B - Application Administration Key (AES192)
00DB3F001430128A01028B019B8C017F8D01008E010A8F0103

# ADD KEY - 9B - Application Administration Key (AES256)
00DB3F001430128A01028B019B8C017F8D01008E010C8F0103

# ADD KEY - 9C - Digital Signature Key (RSA2048) - Generate Only
00DB3F001430128A01028B019C8C01028D01008E01078F010C

# ADD KEY - 9D - Key Management Key (RSA2048)
00DB3F001430128A01028B019D8C01018D01008E01078F0104

# ADD KEY - 9E - Card Authentication Key (RSA2048)
00DB3F001430128A01028B019E8C017F8D017F8E01078F0104

# ADD KEY - 9E - Card Authentication Key (TDEA3KEY)
00DB3F001430128A01028B019E8C017F8D017F8E01038F0104

# ADD KEY - 9E - Card Authentication Key (AES128)
00DB3F001430128A01028B019E8C017F8D017F8E01088F0104

# ADD KEY - 9E - Card Authentication Key (AES192)
00DB3F001430128A01028B019E8C017F8D017F8E010A8F0104

# ADD KEY - 9E - Card Authentication Key (AES256)
00DB3F001430128A01028B019E8C017F8D017F8E010C8F0104

# ADD KEY - 82 - Retired Key Management Key 01 (RSA2048)
00DB3F001430128A01028B01828C01018D01008E01078F0104

# ADD KEY - 83 - Retired Key Management Key 02 (RSA2048)
00DB3F001430128A01028B01838C01018D01008E01078F0104

# ADD KEY - 84 - Retired Key Management Key 03 (RSA2048)
00DB3F001430128A01028B01848C01018D01008E01078F0104

# ADD KEY - 85 - Retired Key Management Key 04 (RSA2048)
00DB3F001430128A01028B01858C01018D01008E01078F0104

# ADD KEY - 86 - Retired Key Management Key 05 (RSA2048)
00DB3F001430128A01028B01868C01018D01008E01078F0104

# ADD KEY - 87 - Retired Key Management Key 06 (RSA2048)
00DB3F001430128A01028B01878C01018D01008E01078F0104

# ADD KEY - 88 - Retired Key Management Key 07 (RSA2048)
00DB3F001430128A01028B01888C01018D01008E01078F0104

# ADD KEY - 89 - Retired Key Management Key 08 (RSA2048)
00DB3F001430128A01028B01898C01018D01008E01078F0104

# ADD KEY - 8A - Retired Key Management Key 09 (RSA2048)
00DB3F001430128A01028B018A8C01018D01008E01078F0104

# ADD KEY - 8B - Retired Key Management Key 10 (RSA2048)
00DB3F001430128A01028B018B8C01018D01008E01078F0104

# ADD KEY - 8C - Retired Key Management Key 11 (RSA2048)
00DB3F001430128A01028B018C8C01018D01008E01078F0104

# ADD KEY - 8D - Retired Key Management Key 12 (RSA2048)
00DB3F001430128A01028B018D8C01018D01008E01078F0104

# ADD KEY - 8E - Retired Key Management Key 13 (RSA2048)
00DB3F001430128A01028B018E8C01018D01008E01078F0104

# ADD KEY - 8F - Retired Key Management Key 14 (RSA2048)
00DB3F001430128A01028B018F8C01018D01008E01078F0104

# ADD KEY - 90 - Retired Key Management Key 15 (RSA2048)
00DB3F001430128A01028B01908C01018D01008E01078F0104

# ADD KEY - 91 - Retired Key Management Key 16 (RSA2048)
00DB3F001430128A01028B01918C01018D01008E01078F0104

# ADD KEY - 92 - Retired Key Management Key 17 (RSA2048)
00DB3F001430128A01028B01928C01018D01008E01078F0104

# ADD KEY - 93 - Retired Key Management Key 18 (RSA2048)
00DB3F001430128A01028B01938C01018D01008E01078F0104

# ADD KEY - 94 - Retired Key Management Key 19 (RSA2048)
00DB3F001430128A01028B01948C01018D01008E01078F0104

# ADD KEY - 95 - Retired Key Management Key 20 (RSA2048)
00DB3F001430128A01028B01958C01018D01008E01078F0104
```