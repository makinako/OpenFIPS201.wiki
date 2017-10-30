This section provides guidance on configuring and deploying OpenFIPS201 in your environment. It only concerns the card application itself and does not cover card issuance, user or certificate management, network security or device configuration.

# Target card requirements




# Installation Process

## Retrieve the source code


## Configure the applet

In the source code tree is the file Config.java, which contains all of the compile-time configuration parameters and defaults values.



Also, a pre-defined script that complies with NIST SP800-73-4 is defined [[here|Pre-Personalisation#default-pre-personalisation-script]].

To make integration simple, the PIV 'CHANGE REFERENCE DATA' command is used for this purpose with the following changes:
* The command will only work under a Secure Channel Protocol session with the CEnc and CMac options set
* The data content does not need to contain the old reference value

