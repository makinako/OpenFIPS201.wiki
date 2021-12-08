To maintain a high level of flexibility, OpenFIPS201 deliberately does not define any data objects or key references. Instead, it provides a simple pre-personalisation command so these can be defined by your card/application management system.

Of course if you want your applet to be PIV-compliant, you must have a pre-defined set of data objects and keys from NIST SP800-73-4, so a script has been provided below that defines all mandatory and optional PIV objects. 

If this is all you need, [[click here to go to the script|Pre-Personalisation#default-pre-personalisation-script]].



# CHANGES

A number of changes have been made to the pre-personalisation commands, some of which unfortunately will break your existing issuance scripts. 

1. The `id` parameter is now an `OCTET STRING` and now permits 1-3 bytes to be defined. Internally we still only look at the LSB byte as the ID, but in future this will be stored and matched in full. You can still define single-byte ID's for data objects if you like, but we recommend moving to the full PIV identifiers.
2. `Key Role` has changed to explicitly define the permitted key operations in general cryptographic terms rather than by the operations defined by the PIV General Authenticate command.
3. A new parameter, `Key Attribute` has been added to define permissions for keys. Note that all attributes are restrictive by default (i.e. unless you set the attribute, it will default to the least-permissive behaviour).
4. The `admin` attribute is now under `Key Attribute` rather than `Key Role`
5. `occ` has been added for biometric support (RFU as of now, but watch this space)



# Pre-Personalisation Command

To make integration simple, the PIV 'PUT DATA' APDU is used for pre-personalisation, with the following changes:

* The command will only work under a Secure Channel Protocol session with the CENC and CMAC options set
* The P1/P2 value must be set to 3F00 instead of 3FFF used by the normal PUT DATA command.
* The data content must conform to the basic ASN.1 structure defined below and encoded with BER-TLV.

## ASN.1 Format

```asn.1
OpenFIPS201-PUT-DATA-Schema DEFINITIONS IMPLICIT TAGS ::= 
BEGIN
  Operation ::= ENUMERATED {
	undefine	(0),		
	dataObject	(1),
	key			(2)
  }  
  AccessMode ::= ENUMERATED {
	-- This object may never be accessed (typically used for restricting contactless)
	never		(0),

	-- PIN verification can be used to access this object
	pin		(1),  
	
	-- PIN verification must immediately precede every access to this object
	pinAlways	(2),

	-- Biometric On-Card Comparison may be used to access this object
    	occ		(4),  
	
	-- This object may be accessed without any verification (free access).
	always		(127)
  }
  
  KeyRole ::= ENUMERATED {
	undefined	(0),

    	-- This key can be used for card/host authentication
    	--   SYM: Supported for all types
    	--   RSA: Not supported (RSA authentication is just signing)
    	--   ECC: Not supported (ECC authentication is just signing)
	authenticate	(1),
	
	-- This key can be used for key establishment schemes
	--   SYM: Not supported
	--   RSA: RSA Key Management (decryption)
	--   ECC: ECDH
	keyEstablish	(2),

	-- This key can be used for digital signature generation
	--   SYM: Not supported (Could be a CMAC mechanism in the future?)
	--   RSA: RSA Digital Signature
	--   ECC: ECDSA
	sign		(4),

    	-- RFU
	verify		(8),
	
    	-- This key can be used for secure messaging establishment
    	--   SYM: Not supported
    	--   RSA: Not supported
    	--   ECC: Opacity ZKM (CVC and CVC hash elements must be set)
	secureMessaging	(16),
	
	-- RFU
	encrypt		(32),
	
	-- RFU
	decrypt		(64)
  }
  
  KeyAttribute ::= ENUMERATED {
	undefined	(0),
	
	-- Authentication with this cryptographic key permits PIV administrative functions
	-- Applies To: Symmetric keys only (TDEA / AES)
	admin		(1),

    	-- This symmetric key permits INTERNAL authentication (encrypting a challenge).
    	-- NOTE: Don't ever use this as it opens up oracle attacks! See SECURITY.MD
    	-- SYM: Supported
    	-- RSA: Not supported
    	-- ECC: Not supported
	permitInternal	(2),

    	-- This symmetric key permits EXTERNAL authentication (host authentication).
	-- NOTE: Using this method does not provide any authentication of the card,
	--       so it is recommended to use MUTUAL authentication only.
    	--   SYM: Supported
    	--   RSA: Not supported
    	--   ECC: Not supported
	permitExternal	(4),
	
	-- Permits this key to be imported (as opposed to generated)
	-- Applies To: All keys (this MUST be set for symmetric keys)
	importable	(10)
  }

  Command ::= SEQUENCE {
	operation	[10] Operation,
	id		[11] OCTET STRING (SIZE(1..3)),
	modeContact	[12] AccessMode,
	modeContactless	[13] AccessMode,
	keyMechanism	[14] INTEGER (0..127) OPTIONAL,
	keyRole		[15] KeyRole OPTIONAL,
	keyAttribute	[16] KeyAttribute OPTIONAL
  }
END
```







## Example Command - Create Data Object

The following shows an example of the BER-TLV generated payload, which creates the CARD CAPABILITY CONTAINER data object (Tag 5FC107):

```
30 0C 	# ASN.1 Sequence and Length
    8A 01 01	 # Operation (Set to 'dataObject' = 01h)
    8B 03 5FC107 # PIV object identifier
    8C 01 7F	 # Mode Contact (Set to 'always' = 127)
    8D 01 7F	 # Mode Contactless (Set to 'always' = 127)
```

And the PUT DATA command APDU (ignoring SCPxx encryption and mac'ing) looks like:

    00DB3F0010300E8A01018B035FC1078C017F8D017F

## Example Command - Create Key

The following shows an example of the same command being used to create a key (in this case, the 9B administrative key):

```
30 12		# ASN.1 Sequence and Length
    8A 01 02	# Operation (Set to 'key' = 2)
    8B 01 9B	# Identifier
    8C 01 7F	# Mode Contact (Set to 'always' = 127)
    8D 01 00	# Mode Contactless (Set to 'never' = 0)
    8E 01 03	# Mechanism (Set to TDEA 3KEY = 3)
    8F 01 01	# Role (Set to 'authenticate' = 1)
    90 01 11	# Attributes (Set to 'admin' + 'importable' = 11h)
```

And the PUT DATA command APDU (ignoring SCPxx encryption and mac'ing) looks like:

    00DB3F001730158A01028B019B8C017F8D01008E01038F0101900111



# Default Pre-Personalisation Script

The script below configures the filesystem to conform to the NIST PIV default filesystem. 

*NOTE: To execute the script below, convert it to your favourite script format. Remember, you must be authenticated to a GlobalPlatform Secure Channel (SCPxx) session with encryption and data integrity (CENC+CMAC) enabled, or OpenFIPS201 will reject the commands.*

```
# ADD DATA OBJECT - 5FC107 - Card Capability Container
00DB3F0010300E8A01018B035FC1078C017F8D0100

# ADD DATA OBJECT - 5FC102 - Cardholder Unique Identifier
00DB3F0010300E8A01018B035FC1028C017F8D017F

# ADD DATA OBJECT - 5FC105 - X509 Certificate for PIV Authentication
00DB3F0010300E8A01018B035FC1058C017F8D0100

# ADD DATA OBJECT - 5FC103 - Cardholder Fingerprints
00DB3F0010300E8A01018B035FC1038C01018D0100

# ADD DATA OBJECT - 5FC106 - Security Object
00DB3F0010300E8A01018B035FC1068C017F8D0100

# ADD DATA OBJECT - 5FC108 - Cardholder Facial Image
00DB3F0010300E8A01018B035FC1088C01018D0100

# ADD DATA OBJECT - 5FC101 - X509 Certificate for Card Authentication
00DB3F0010300E8A01018B035FC1018C017F8D017F

# ADD DATA OBJECT - 5FC10A - X509 Certificate for Digital Signature
00DB3F0010300E8A01018B035FC10A8C017F8D0100

# ADD DATA OBJECT - 5FC10B - X509 Certificate for Key Management
00DB3F0010300E8A01018B035FC10B8C017F8D0100

# ADD DATA OBJECT - 5FC109 - Printed Information
00DB3F0010300E8A01018B035FC1098C01018D0100

# ADD DATA OBJECT - 5FC122 - Secure Messaging Signer (1)
00DB3F0010300E8A01018B035FC1098C01018D0100

# ADD DATA OBJECT - 5FC122 - Secure Messaging Signer
00DB3F0010300E8A01018B035FC1098C01018D0100

# ADD DATA OBJECT - 7E - Discovery Object
00DB3F000E300C8A01018B017E8C017F8D017F

# ADD DATA OBJECT - 5FC10C - Key History Object
00DB3F0010300E8A01018B035FC10C8C017F8D0100

# ADD DATA OBJECT - 5FC10D - Retired X509 Certificate for Key Management 1
00DB3F0010300E8A01018B035FC10D8C017F8D0100

# ADD DATA OBJECT - 5FC10E - Retired X509 Certificate for Key Management 2
00DB3F0010300E8A01018B035FC10E8C017F8D0100

# ADD DATA OBJECT - 5FC10F - Retired X509 Certificate for Key Management 3
00DB3F0010300E8A01018B035FC10F8C017F8D0100

# ADD DATA OBJECT - 5FC110 - Retired X509 Certificate for Key Management 4
00DB3F0010300E8A01018B035FC1108C017F8D0100

# ADD DATA OBJECT - 5FC111 - Retired X509 Certificate for Key Management 5
00DB3F0010300E8A01018B035FC1118C017F8D0100

# ADD DATA OBJECT - 5FC112 - Retired X509 Certificate for Key Management 6
00DB3F0010300E8A01018B035FC1128C017F8D0100

# ADD DATA OBJECT - 5FC113 - Retired X509 Certificate for Key Management 7
00DB3F0010300E8A01018B035FC1138C017F8D0100

# ADD DATA OBJECT - 5FC114 - Retired X509 Certificate for Key Management 8
00DB3F0010300E8A01018B035FC1148C017F8D0100

# ADD DATA OBJECT - 5FC115 - Retired X509 Certificate for Key Management 9
00DB3F0010300E8A01018B035FC1158C017F8D0100

# ADD DATA OBJECT - 5FC116 - Retired X509 Certificate for Key Management 10
00DB3F0010300E8A01018B035FC1168C017F8D0100

# ADD DATA OBJECT - 5FC117 - Retired X509 Certificate for Key Management 11
00DB3F0010300E8A01018B035FC1178C017F8D0100

# ADD DATA OBJECT - 5FC118 - Retired X509 Certificate for Key Management 12
00DB3F0010300E8A01018B035FC1188C017F8D0100

# ADD DATA OBJECT - 5FC119 - Retired X509 Certificate for Key Management 13
00DB3F0010300E8A01018B035FC1198C017F8D0100

# ADD DATA OBJECT - 5FC11A - Retired X509 Certificate for Key Management 14
00DB3F0010300E8A01018B035FC11A8C017F8D0100

# ADD DATA OBJECT - 5FC11B - Retired X509 Certificate for Key Management 15
00DB3F0010300E8A01018B035FC11B8C017F8D0100

# ADD DATA OBJECT - 5FC11C - Retired X509 Certificate for Key Management 16
00DB3F0010300E8A01018B035FC11C8C017F8D0100

# ADD DATA OBJECT - 5FC11D - Retired X509 Certificate for Key Management 17
00DB3F0010300E8A01018B035FC11D8C017F8D0100

# ADD DATA OBJECT - 5FC11E - Retired X509 Certificate for Key Management 18
00DB3F0010300E8A01018B035FC11E8C017F8D0100

# ADD DATA OBJECT - 5FC11F - Retired X509 Certificate for Key Management 19
00DB3F0010300E8A01018B035FC11F8C017F8D0100

# ADD DATA OBJECT - 5FC120 - Retired X509 Certificate for Key Management 20
00DB3F0010300E8A01018B035FC1208C017F8D0100

# ADD DATA OBJECT - 5FC121 - Cardholder Iris Images
00DB3F0010300E8A01018B035FC1218C01018D0100

# ADD DATA OBJECT - 7F61 - Biometric Information Templates Group Template
00DB3F000F300D8A01018B027F618C017F8D017F

# ADD KEY - 04 - PIV Authentication Key (SM-CS2)
00DB3F001730158A01028B01048C017F8D017F8E01278F0110900110

# ADD KEY - 04 - PIV Authentication Key (SM-CS7)
00DB3F001730158A01028B01048C017F8D017F8E012E8F0110900110

# ADD KEY - 9A - PIV Authentication Key (RSA2048)
00DB3F001730158A01028B019A8C01018D01008E01078F0104900110

# ADD KEY - 9A - PIV Authentication Key (ECC256)
00DB3F001730158A01028B019A8C01018D01008E01118F0104900110

# ADD KEY - 9B - Application Administration Key (TDEA3KEY)
00DB3F001730158A01028B019B8C017F8D01008E01038F0101900111

# ADD KEY - 9B - Application Administration Key (AES128)
00DB3F001730158A01028B019B8C017F8D01008E01088F0101900111

# ADD KEY - 9B - Application Administration Key (AES192)
00DB3F001730158A01028B019B8C017F8D01008E010A8F0101900111

# ADD KEY - 9B - Application Administration Key (AES256)
00DB3F001730158A01028B019B8C017F8D01008E010C8F0101900111

# ADD KEY - 9C - Digital Signature Key (RSA2048)
00DB3F001730158A01028B019C8C01028D01008E01078F0104900110

# ADD KEY - 9C - Digital Signature Key (ECC256)
00DB3F001730158A01028B019C8C01028D01008E01118F0104900110

# ADD KEY - 9C - Digital Signature Key (ECC384)
00DB3F001730158A01028B019C8C01028D01008E01148F0104900110

# ADD KEY - 9D - Key Management Key (RSA2048)
00DB3F001730158A01028B019D8C01018D01008E01078F0102900110

# ADD KEY - 9D - Key Management Key (ECC256)
00DB3F001730158A01028B019D8C01018D01008E01118F0102900110

# ADD KEY - 9D - Key Management Key (ECC384)
00DB3F001730158A01028B019D8C01018D01008E01148F0102900110

# ADD KEY - 9E - Card Authentication Key (RSA2048)
00DB3F001730158A01028B019E8C017F8D017F8E01078F0104900110

# ADD KEY - 9E - Card Authentication Key (ECC256)
00DB3F001730158A01028B019E8C017F8D017F8E01118F0104900110

# ADD KEY - 9E - Card Authentication Key (TDEA3KEY)
00DB3F001730158A01028B019E8C017F8D017F8E01038F0101900110

# ADD KEY - 9E - Card Authentication Key (AES128)
00DB3F001730158A01028B019E8C017F8D017F8E01088F0101900110

# ADD KEY - 9E - Card Authentication Key (AES192)
00DB3F001730158A01028B019E8C017F8D017F8E010A8F0101900110

# ADD KEY - 9E - Card Authentication Key (AES256)
00DB3F001730158A01028B019E8C017F8D017F8E010C8F0101900110

# ADD KEY - 82 - Retired Key Management Key 01 (RSA2048)
00DB3F001730158A01028B01828C01018D01008E01078F0102900110

# ADD KEY - 83 - Retired Key Management Key 02 (RSA2048)
00DB3F001730158A01028B01838C01018D01008E01078F0102900110

# ADD KEY - 84 - Retired Key Management Key 03 (RSA2048)
00DB3F001730158A01028B01848C01018D01008E01078F0102900110

# ADD KEY - 85 - Retired Key Management Key 04 (RSA2048)
00DB3F001730158A01028B01858C01018D01008E01078F0102900110

# ADD KEY - 86 - Retired Key Management Key 05 (RSA2048)
00DB3F001730158A01028B01868C01018D01008E01078F0102900110

# ADD KEY - 87 - Retired Key Management Key 06 (RSA2048)
00DB3F001730158A01028B01878C01018D01008E01078F0102900110

# ADD KEY - 88 - Retired Key Management Key 07 (RSA2048)
00DB3F001730158A01028B01888C01018D01008E01078F0102900110

# ADD KEY - 89 - Retired Key Management Key 08 (RSA2048)
00DB3F001730158A01028B01898C01018D01008E01078F0102900110

# ADD KEY - 8A - Retired Key Management Key 09 (RSA2048)
00DB3F001730158A01028B018A8C01018D01008E01078F0102900110

# ADD KEY - 8B - Retired Key Management Key 10 (RSA2048)
00DB3F001730158A01028B018B8C01018D01008E01078F0102900110

# ADD KEY - 8C - Retired Key Management Key 11 (RSA2048)
00DB3F001730158A01028B018C8C01018D01008E01078F0102900110

# ADD KEY - 8D - Retired Key Management Key 12 (RSA2048)
00DB3F001730158A01028B018D8C01018D01008E01078F0102900110

# ADD KEY - 8E - Retired Key Management Key 13 (RSA2048)
00DB3F001730158A01028B018E8C01018D01008E01078F0102900110

# ADD KEY - 8F - Retired Key Management Key 14 (RSA2048)
00DB3F001730158A01028B018F8C01018D01008E01078F0102900110

# ADD KEY - 90 - Retired Key Management Key 15 (RSA2048)
00DB3F001730158A01028B01908C01018D01008E01078F0102900110

# ADD KEY - 91 - Retired Key Management Key 16 (RSA2048)
00DB3F001730158A01028B01918C01018D01008E01078F0102900110

# ADD KEY - 92 - Retired Key Management Key 17 (RSA2048)
00DB3F001730158A01028B01928C01018D01008E01078F0102900110

# ADD KEY - 93 - Retired Key Management Key 18 (RSA2048)
00DB3F001730158A01028B01938C01018D01008E01078F0102900110

# ADD KEY - 94 - Retired Key Management Key 19 (RSA2048)
00DB3F001730158A01028B01948C01018D01008E01078F0102900110

# ADD KEY - 95 - Retired Key Management Key 20 (RSA2048)
00DB3F001730158A01028B01958C01018D01008E01078F0102900110
```