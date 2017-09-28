This section provides guidance on configuring and deploying OpenFIPS201 in your environment. It only concerns the card application itself and does not cover card issuance, user or certificate management, network security or device configuration.


## Applet Features

The following configuration flags are available within the applet:

| **Feature** | **Description** | **Default Value** |
| --- | --- | --- |
| FEATURE_PIV_TEST_VECTORS | This must only be enabled for protocol debugging and analysis, as this forces the applet to use FIXED values for cryptographic nonces and will cripple security. | False
| FEATURE_PIN_GLOBAL_VERIFY | Indicates that the optional 'Global PIN' feature of PIV is enabled. | False
| FEATURE_PIN_GLOBAL_CHANGE | Indicates that the Global PIN may be updated by the PIV applet. | False
| FEATURE_PIN_INIT_DEFAULT | Indicates that the PIN will be set to a default value at applet instantiation. | False
| FEATURE_PUK_CHANGE | Indicates that the PUK may be updated by the PIV applet. | True
| FEATURE_PUK_INIT_DEFAULT | Indicates that the PUK will be set to a default value at applet instantiation. | False
| FEATURE_RESTRICT_ADMIN_TO_CONTACT | If set to true, administrative commands (those that require either an authentication with the 9B key or a GP Secure Channel) will fail on the contactless interface. | True
| FEATURE_RESTRICT_PUK_TO_CONTACT | If set to true, a call to RESET RETRY COUNTER will fail on the contactless interface. | True


## PIV Data Object Definitions

## PIV Key Definitions
