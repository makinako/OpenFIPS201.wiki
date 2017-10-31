### Development Goals

* **Simplicity and Readability** - The code is designed to be clean and as close an interpretation of the document as possible, using the document terms wherever possible.
* **Flexibility** - The file system, access control rules and applet behaviour are all configured from a single class before compilation, allowing for strict compliance to PIV or to allow for additional data objects or security requirements (PIV-I or CIV for example).
* **Backwards Compatibility** - The target JavaCard Runtime Environment (JCRE) is 2.2.2, allowing for compatibility with as many hardware platforms as possible.
* **Production Quality** - The project aims to be of a quality that can be used directly in a production environment and (eventually) be submitted for certification.
* **Low Memory Footprint** - Although the file system itself is capable of taking up enormous amounts of EEPROM, the applet itself is designed to reduce the EEPROM and RAM footprint. Data Object arrays are only allocated when first written to and the APDU buffer is used where possible for intermediate operations.


### Building OpenFIPS201

First, you'll need to grab the latest OpenFIPS201 master branch:

    git clone https://github.com/makinako/OpenFIPS201.git

To simplify the build process, the following third-party tools are already included in the repository under the *tools* directory:
* Apache Ant (Apache Software Foundation, <https://ant.apache.org/>)
* ant-javacard (Martin Paljak, <https://github.com/martinpaljak/ant-javacard>)
* Javacard SDK 2.2.2 (Oracle, <http://www.oracle.com/technetwork/java/embedded/javacard/overview/index.html>)

In addition, the Oracle Java SE JDK and JRE must be installed (JDK v9 is not recommended). (<http://www.oracle.com/technetwork/java/javase/downloads/index.html>)



### Build Process

From the root repository folder:

1. Go to the build folder
2. Edit the **build.cmd** and set the 'JDK' environment variable to the version you have installed.
2. Optionally, edit the **build.xml** ant configuration file, overriding any default build properties at the top (this is where you can change the target Javacard or GlobalPlatform version in particular).
3. Type **build.cmd**, which will build the CAP file to the *./bin* folder and the intrinsic documentation to the *./doc* folder.


### Applet Configuration

The OpenFIPS201 source contains a file ***Config.java***, which drives the advanced behaviour of the applet. Each feature / parameter is described below, along with the requirement for compliance with NIST SP800-73-4.

#### Features

| **Feature** | **Description** | **Default Value** |
| --- | --- | :-: |
| PIV TEST VECTORS | This must only be enabled for protocol debugging and analysis, as this forces the applet to use FIXED values for cryptographic nonces and will cripple security.<br><b>SP800-73-4 Requirement: Must be set to false</b> | False
| RESTRICT SCP TO CONTACT | If set to true, an authentication to GlobalPlatform will fail on the contactless interface.<br><b>SP800-73-4 Requirement: Issuer-defined</b> | True
| ERROR ON EMPTY DATA OBJECT | 	If set to true, a call to GET DATA for an object that exists in the file system, but which has not been initialised with data will result in SW_FILE_NOT_FOUND. If set to false, it will return an empty data field with SW OK.<br><b>SP800-73-4 Requirement: Issuer-defined</b> | False
| DISCOVERY OBJECT DEFAULT | If set to true, when the discovery object is created it will automatically be populated with a default value based on the configured parameters (specifically the PIN policy element dynamic elements).<br><b>SP800-73-4 Requirement: Issuer-defined</b> | True
| PIN CARD ENABLED |Indicates that the mandatory PIV Card Application PIN satisfies the PIV Access Control Rules (ACRs) for command execution and data object access.<br><b>SP800-73-4 Requirement: Issuer-defined</b> | False
| PIN GLOBAL ENABLED | Indicates that the optional 'Global PIN' feature of PIV is enabled.<br><b>SP800-73-4 Requirement: Issuer-defined</b> | False
| PIN GLOBAL PREFERRED | Indicates that the Global PIN is the primary PIN used to satisfy the PIV ACRs for command execution and object access.<br><b>SP800-73-4 Requirement: Issuer-defined</b> | False
| PIN GLOBAL CHANGE | Indicates that the Global PIN may be updated by the PIV applet.<br><b>SP800-73-4 Requirement: Issuer-defined</b> | False
| PIN INIT RANDOM | Indicates that the PIN will be set to a random value at applet instantiation. If this is set to False, it will be set to a default value defined in the same Config file (DEFAULT PIN).<br><b>SP800-73-4 Requirement: Issuer-defined</b> | True
| PUK CHANGE | Indicates that the PUK may be updated by the PIV applet.<br><b>SP800-73-4 Requirement: Issuer-defined</b> | True
| PUK INIT RANDOM | Indicates that the PUK will be set to a random value at applet instantiation. If this is set to False, it will be set to a default value defined in the same Config file (DEFAULT PUK).<br><b>SP800-73-4 Requirement: Issuer-defined</b> | True
| PIN OVER CONTACTLESS | Permits the PIN or Global PIN to be used over contactless without the need for the VCI condition.<br><b>SP800-73-4 Requirement: Must be set to false</b> | False
| PUK OVER CONTACTLESS | Permits the PUK to be used over contactless without the need for the VCI condition.<br><b>SP800-73-4 Requirement: Must be set to false</b> | False

#### PIN and PUK Settings

| **Parameter** | **Description** | **Default Value** |
| --- | --- | :-: |
| PIN RETRIES | The number of retries before the PIN object is blocked.<br><b>SP800-73-4 Requirement: Issuer-defined</b>  | 6
| PIN RETRIES INTERMEDIATE | The number of retries before the PIN object is blocked on the contactless interface only.<br><b>SP800-73-4 Requirement: Issuer-defined</b> | 1
| PUK RETRIES | The number of retries before the PUK object is blocked.<br><b>SP800-73-4 Requirement: Issuer-defined</b> | 6
| PUK RETRIES INTERMEDIATE | The number of retries before the PIN object is blocked on the contactless interface only.<br><b>SP800-73-4 Requirement: Issuer-defined</b> | 1
| PIN LENGTH MIN | The minimum length of the PIN value (SP800-73-4 default is '6' - NOTE: Changing this value from its default will break PIV compliance).<br><b>SP800-73-4 Requirement: Must be set to 6</b> | 6
| PIN LENGTH MAX | The maximum length of the PIN value (SP800-73-4 default is '8' - NOTE: Changing this value from its default will break PIV compliance).<br><b>SP800-73-4 Requirement: Must be set to 8</b> | 8 

### Developer Documentation

The most useful documentation is the NIST SP800-73-4 specification and its supporting documents. Aside from this, there is a quite a lot of intrinsic documentation in the code and the generated Javadoc output is also quite useful.

### Testing

There is currently unit tests developed for in-house use and these have not yet been released, however OpenFIPS201 has been tested against the NIST PIV Test Runner tool, which is used in the accreditation process.

To see how to set this up in your environment, go to [[Testing]].
