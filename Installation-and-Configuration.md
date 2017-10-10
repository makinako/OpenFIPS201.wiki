This section provides guidance on configuring and deploying OpenFIPS201 in your environment. It only concerns the card application itself and does not cover card issuance, user or certificate management, network security or device configuration.

# Target card requirements

OpenFIPS201 (and PIV in general) places a number of minimum requirements on any smart-card it is installed and used on. If the applet fails to load, it is most likely because the smartcard fails to meet one or more criteria.

The requirements are:
1) Javacard 2.2.2 or above
2) GlobalPlatform 2.1.1 or above
3) Support for Secure Channel Protocol authentication with the CENC (command encryption) and CMAC (command MAC) attributes
4) The JCRE must support the following cryptographic primitives:
    - Cipher.ALG_AES_BLOCK_128_ECB_NOPAD
    - Cipher.ALG_RSA_NOPAD
    - Cipher.ALG_DES_ECB_NOPAD
    - RandomData.ALG_SECURE_RANDOM
    - OwnerPIN
    - org.globalplatform.CVM
5) A minimum of *xxxx* bytes of EEPROM and *yyyy* bytes of CLEAR_ON_RESET transient memory (RAM).


# Installation Process

In most installations, building the OpenFIPS201 project will be necessary due to the compile-time parameters that are used to drive the applet functionality. Defaults are provided, but they must be at the very least inspected against your specific enterprise requirements.

The following steps are typically necessary to configure OpenFIPS201:

## Retrieve the source code

    git clone https://github.com/makinako/OpenFIPS201.git

## Configure the applet

In the source code tree is the file Config.java, which contains all of the compile-time configuration parameters and defaults values.


### Applet Features
The following configuration flags are available within the applet:

| **Feature** | **Description** | **Default Value** |
| --- | --- | --- |
| FEATURE_PIV_TEST_VECTORS | This must only be enabled for protocol debugging and analysis, as this forces the applet to use FIXED values for cryptographic nonces and will cripple security. | False
| FEATURE_PIN_CARD_ENABLED |Indicates that the mandatory PIV Card Application PIN satisfies the PIV Access Control Rules (ACRs) for command execution and data object access. | False
| FEATURE_PIN_GLOBAL_ENABLED | Indicates that the optional 'Global PIN' feature of PIV is enabled. | False
| FEATURE_PIN_GLOBAL_PREFERRED | Indicates that the Global PIN is the primary PIN used to satisfy the PIV ACRs for command execution and object access. | False
| FEATURE_PIN_GLOBAL_CHANGE | Indicates that the Global PIN may be updated by the PIV applet. | False
| FEATURE_PIN_INIT_RANDOM | Indicates that the PIN will be set to a random value at applet instantiation. If this is set to False, it will be set to a default value defined in the same Config file (DEFAULT_PIN) | True
| FEATURE_PUK_CHANGE | Indicates that the PUK may be updated by the PIV applet. | True
| FEATURE_PUK_INIT_RANDOM | Indicates that the PUK will be set to a random value at applet instantiation. If this is set to False, it will be set to a default value defined in the same Config file (DEFAULT_PUK) | True
| FEATURE_PIN_OVER_CONTACTLESS | Permits the PIN or Global PIN to be used over contactless without the need for the VCI condition. | False
| FEATURE_PUK_OVER_CONTACTLESS | Permits the PUK to be used over contactless without the need for the VCI condition. | False
| FEATURE_RESTRICT_ADMIN_TO_CONTACT | If set to true, administrative commands (those that require either an authentication with the 9B key or a GP Secure Channel) will fail on the contactless interface. | True
| FEATURE_ERROR_ON_EMPTY_DATA_OBJECT | 	If set to true, a call to GET DATA for an object that exists in the file system, but which has not been initialised with data will result in SW_FILE_NOT_FOUND. If set to false, it will return an empty data field with SW_OK. | False
| FEATURE_DISCOVERY_OBJECT_DEFAULT | If set to true, when the discovery object is created it will automatically be populated with a default value based on the configured parameters (specifically the PIN policy element dynamic elements). | True

### PIN configuration

| **Parameter** | **Description** | **Default Value** |
| --- | --- | --- |
| PIN_RETRIES | The number of retries before the PIN object is blocked  | 6
| PIN_RETRIES_INTERMEDIATE | The number of retries before the PIN object is blocked on the contactless interface | 1
| PUK_RETRIES | The number of retries before the PUK object is blocked | 6
| PUK_RETRIES_INTERMEDIATE | The number of retries before the PIN object is blocked on the contactless interface | 1
| PIN_LENGTH_MIN | The minimum length of the PIN value (SP800-73-4 default is '6' - NOTE: Changing this value from its default will break PIV compliance) | 6
| PIN_LENGTH_MAX | The maximum length of the PIN value (SP800-73-4 default is '8' - NOTE: Changing this value from its default will break PIV compliance) 

### Applet Loading

Once compiled, the applet must be loaded onto the card. The following notes apply:
* As per [SP800-73-4](http://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-73-4.pdf) specification, OpenFIPS201 must be set as the default applet for interoperability
* If the GLOBAL PIN functionality is enabled, the 'CVM MANAGEMENT' attribute must also be set
* If OpenFIPS201 is to be managed by an entity other than the card manager, a Supplementary Security Domain should be created for the applet and separate key values should be used to that of the Issuer Security Domain values.

### Pre-Personalisation (File System)

To maintain a high level of flexibility, OpenFIPS201 deliberately does not define any data objects or key references. Instead, it provides a simple pre-personalisation interface where these can be defined by the card/application management system.

To make integration simple, the PIV 'PUT DATA' command is used for this purpose with the following changes:
* The command will only work under a Secure Channel Protocol session with the CEnc and CMac options set
* The P1/P2 value must be set to 3F00 instead of 3FFF used by the normal PUT DATA command.
* The data content must confirm to a basic ASN.1 structure defined below (see !! TODO: REF !!).

```

PIV-Admin-Schema DEFINITIONS IMPLICIT TAGS ::= 
BEGIN
  Operation ::= ENUMERATED {
	undefine	(0),
	dataObject	(1),
	key		(2)
  }
  KeyRole ::= ENUMERATED {
	undefined	(0),
	admin		(1),
	authInternal	(2),
	authExternal	(4)
  }
  AccessMode ::= ENUMERATED {
	never		(0),
	pin		(1),
	pinAlways	(2),
	scp		(16),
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

The following shows an example, which generates the CARD CAPABILITY CONTAINER object (Tag 5FC107) in BER-TLV:

```
30 0C		# ASN.1 Sequence and Length
    8A 01 01	# Operation (Set to 'dataObject' = 01h)
    8B 01 07	# Identifier (The common 5FC1 values are ignored)
    8C 01 7F	# Mode Contact (Set to 'always' = 127)
    8D 01 7F	# Mode Contactless (Set to 'always' = 127)
```

And the PUT DATA command (without SCP encryption and mac'ing) looks like:

    00 DB 3F 00 30 0C 8A 01 01 8B 01 07 8C 01 7F 8D 01 7F 

### Pre-Personalisation (Key Values)

OpenFIPS201 supports the following administrative commands in addition to those specified by PIV:
* Injection of symmetric keys
* Injection of asymmetric key pairs
* Settings default card PIN and card PUK values

To make integration simple, the PIV 'CHANGE REFERENCE DATA' command is used for this purpose with the following changes:
* The command will only work under a Secure Channel Protocol session with the CEnc and CMac options set
* The data content does not need to contain the old reference value

