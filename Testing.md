## Functional and Interoperability Testing

NIST has supplied testing documentation and software that is used to perform black-box testing of a PIV applet and/or middleware component. 

OpenFIPS201 has been tested using this software, excluding tests that fall into a number of categories:
* Unsupported features (i.e. Secure Messaging and Virtual Contact Interface)
* Inapplicable (i.e. A middleware test)
* Data Format Validation (It tests the contents of a data object, which is outside the scope of the Card Application to enforce)

The document and software links can be found here:
* [PIV Card Application and Middleware Interface Test Guidelines (SP 800-73-4 Compliance)](http://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-85A-4.pdf)
* [NIST PIV Test Runner](https://csrc.nist.gov/Projects/PIV/Download) (Requires a password, which can be obtained from NIST with instructions provided on their web site)

#### Installation Requirements

PIV Test Runner requires the following:

* Microsoft Windows XP or above
* At least 40MB disk space
* [Oracle Java Runtime Environment (JRE) version 1.8 (Java 8) or later](http://java.com/en/)
* "The Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 6.0" (http://www.oracle.com/technetwork/java/embedded/embedded-se/downloads/jce-7-download-432124.html)
* 1 x contact (ISO-7816) PC/SC compliant reader
* 1 x contactless (ISO-14443) PC/SC compliant reader
* 2 x Javacard / GlobalPlatform smartcards


#### Installation and Configuration

1. Download and install the PIV Test Runner (from the above link) to a writable folder
2. Execute startTestRunner_SP800_73_4.bat in the install directory
3. Open the [OPENFIPS201.xml configuration file](https://github.com/makinako/OpenFIPS201/blob/master/tools/piv_test_runner/config/OpenFIPS201.xml)
4. Customise the following configuration settings to your test readers

	- Configuration / Connectivity / Contact Reader Name
	- Configuration / Connectivity / Contactless Reader Name


#### Test Preparation

1. If you do not already have a compile OpenFIPS201 applet
    * Configure the OpenFIPS201 project (See [Development|Development])
    * Compile the OpenFIPS201 project
2. Load and install the OpenFIPS201 applet onto each target Javacard **with the Default Applet privilege!**
3. Execute the [Pre-Personalisation Script|Pre-Personalisation-Script] on each card
4. Execute the [Example Personalisation Script|Example-Personalisation-Script] on each card

#### Test Execution

Unless you are testing a comprehensive PIV setup (i.e. Middleware and Personalisation system), it is not recommended to use the 'Run All' functionality. Instead, only selected tests should be executed from the list below.

* ChangeReferenceDataCommand (C and CL only)
* GeneralAuthenticateCommand (C and CL only)
* GenerateAsymmetricKeyPairCommand (C and CL only)
* GetDataCommand (C and CL only)
* PutDataCommand (C and CL only)
* ResetRetryCounterCommand (C and CL only)
* ChangeReferenceDataCommand (C and CL only)
* SelectCommand (C1, C2 and CL only)
* VerifyCommand (C and CL only)

These can be executed either individually, or all selected. PIV Test Runner does not appear to provide a mechanism to generate a 'test profile' file.

#### Test Results

PIV Test Runner provides summary test results by clicking on the parent **Test** item. Each test category will show either <span style="color:green">PASS</span>, <span style="color:red">FAIL</span> or blank if they were not executed.

Inside each test sub-category you have the option to select the **Log** tab, which will give detailed diagnostic output for the execution of each test with a summary of each step outcome at the end of the log.

Note that all test numbering maps back to the NIST test documentation described at the start of this page.


#### Test Failures

There are currently two identified test failure in OpenFIPS201:

* **GenerateAsymmetricKeyPairCommand - C.3.2.1 - Step 13 - establish secure messaging keys**

    This test should not be executed as it pertains to Secure Messaging, which is an optional feature of PIV that is not implemented in OpenFIPS201.

* **SelectCommand - C.1.1.2 - Step 6.2 - Reselect applet**

    The requirement is described in SP800-73-4 Part 2 - 3.1.1 - SELECT Card Command:

    >If the currently selected application is the PIV Card Application when the SELECT command is given and the AID in the data field of the SELECT command is either the AID of the PIV Card Application or the right-truncated version thereof, then the PIV Card Application shall continue to be the currently selected card application and the setting of all security status indicators in the PIV Card Application shall be unchanged.

    At present, there doesn't seem to be an obvious way to achieve this in v2.2.2 of the JCRE without some sort of native/proprietary extension, as an identical sequence of events is fired if an applet is reselected, or deselected then selected again. This is being reviewed but at present this requirement isn't met.

    A more detailed analysis of this issue has been documented internally, but may be distributed if needed. To request this information, contact us on piv@makina.com.au.
    