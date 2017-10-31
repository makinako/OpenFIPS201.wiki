OpenFIPS201 (and PIV in general) places a number of minimum requirements on any smart-card it is installed and used on. If the applet fails to load, it is most likely because the smartcard fails to meet one or more criteria.

The requirements are:
1) Javacard 2.2.2 or above. Your JCRE/JVM must support the following implementations:
    - Cipher.ALG_AES_BLOCK_128_ECB_NOPAD
    - Cipher.ALG_RSA_NOPAD
    - Cipher.ALG_DES_ECB_NOPAD
    - RandomData.ALG_SECURE_RANDOM
    - OwnerPIN
2) GlobalPlatform 2.1.1 or above
    - Support for Secure Channel Protocol authentication with encryption and integrity (CENC+CMAC)
    - Support for org.globalplatform.CVM
3) A minimum of **12-15KB** of EEPROM and **512** bytes of CLEAR_ON_RESET transient memory (RAM) (note that a full complement of PIV objects/keys can consume huge amounts of non-volatile memory).

When loading the applet onto the card, the following notes apply:
* As per NIST SP800-73-4, OpenFIPS201 must be set as the default applet for interoperability
* If the GLOBAL PIN functionality is enabled, the 'CVM MANAGEMENT' attribute must also be set or Global PIN updates will fail.
* If OpenFIPS201 is to be managed by an entity other than the card manager, a Supplementary Security Domain should be created for the applet and separate key values should be used to that of the Issuer Security Domain values.
