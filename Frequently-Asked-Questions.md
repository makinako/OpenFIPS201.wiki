### Q: Why does this project exist?
A: This project has been commissioned and funded by the Australian Department of Defence, to provide an open source implementation of the on-card application for the NIST Personal Identity Verification (PIV) standard specified by [FIPS PUB 201-2](https://en.wikipedia.org/wiki/FIPS_201) and [SP800-73-4](http://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-73-4.pdf). 

### Q: What are the OpenFIPS201 project goals?

A: This project aims to be a straight-forward reference implementation of the card application as specified in NIST SP800-73-4. 

* To serve as a commonly shared reference between departments and organisations that wish to interoperate using FIPS-201 for logical and physical access control, both within the context of government departments and the industry at large (i.e. CIV).
* To provide a production quality implementation that can be openly reviewed by the industry in keeping with [Kerckoffs' Principle](https://en.wikipedia.org/wiki/Kerckhoffs%27s_principle).
* To provide a common solution to the gaps in the PIV standard, particularly with regards to card management functions and personalisation
* To potentially provide the basis for formal FIPS 201 token certification

### Q: What is FIPS PUB 201-2 and HSPD-12?
A: Straight from the horses mouth:

> On August 27, 2004, the President signed Homeland Security Presidential Directive 12 (HSPD-12), entitled "Policy for a Common Identification Standard for Federal Employees and Contractors." HSPD-12 required the development and implementation of a government-wide standard for secure and reliable forms of identification for Federal employees and contractors. As required by HSPD-12, the National Institute of Standards and Technology (NIST) developed Federal Information Processing Standard 201 (FIPS 201) titled "Personal Identity Verification (PIV) of Federal Employees and Contractors" in coordination with other government agencies and the private sector. Subsequently, NIST issued several special publications, in support of FIPS 201 to enable interoperable implementations.

>This Standard specifies the architecture and technical requirements for a common identification standard
for Federal employees and contractors. The overall goal is to achieve appropriate security assurance for
multiple applications by efficiently verifying the claimed identity of individuals seeking physical access
to Federally controlled government facilities and logical access to government information systems.

While FIPS PUB 201-2 lays out the overall architecture, requirements and procedures, it is more of an umbrella specification. The detailed technical specifications are described in a number of other documents, the most important of these is *NIST SP800-73-4*, which defines the data model, card application, security and off-card interface (middleware). This project implements the PIV Card Application portion of this document.

The following pages contain links to the standards behind FIPS201-2 and PIV:

* [NIST.FIPS.201-2 - Personal Identity Verification (PIV) of Federal Employees and Contractors](http://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.201-2.pdf) 
* [NIST.SP.800-73-4 - Interfaces for Personal Identity Verification](http://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-73-4.pdf)
* [NIST.SP.800-78-4 - Cryptographic Algorithms and Key Sizes for Personal Identity Verification](http://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-78-4.pdf)
* [NIST.SP.800-96 - PIV Card to Reader Interoperability Guidelines](http://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-96.pdf)


### Q: What is the PIV Card Application?
A: The PIV Card Application provides a number of features:
* It contains a file system that allows reading and writing of a number of files (or Data Objects). It controls access to each Data Object using access control conditions, which require some form of authentication by either the cardholder or the Card Management System.
* It provides a number of authentication mechanisms utilising PIN's, symmetric and asymmetric (PKI) algorithms to authenticate the off-card entity
* It allows digital signatures to be generated and also participates in key establishment mechanisms (encryption)
* It provides a means to generate asymmetric keys on-card to provide high assurance, especially where digital signatures are involved

### Q: What doesn't this implementation do?
A: This revision has a number of optional components left out:
* There is no support for any of the Elliptic Curve cryptographic mechanisms
* The above exclusion means that Secure Messaging or Virtual Contact Interface is also not implemented
* Although the biometric data objects exist, there is no support for biometric On-Card Comparison
* Derived credentials

### Q: When will VCI and/or Secure Messaging be implemented?
A: This is still in discussion, however anyone who wants to contribute support for this earlier, please get in contact!

### Q: Why did you choose Javacard 2.2.2 instead of 3.x?
A: The unfortunate fact is that many smartcards out there are *still* running 2.2.2! There are some really good reasons to go for Javacard 3, but we decided that compatibility with the broad base of Javacard's out there was the more important goal. This could certainly be subject to change.

### Q: Why aren't individual object field values and lengths validated?
A: There are a number of reasons:
1) It isn't practical to validate every object within the applet itself without considerably increasing the code size, while the card management system seems the logical place to have much more robust data validation. 
2) With many PIV middleware/clients out there requiring backwards compatibility and differing interpretations of object requirements, there isn't a simple one-size-fits-all validation for every installation.
3) Some objects are candidates for GZip compression, which would then necessitate on-card deflation to validate

### Q: Does this support PIV-I or CIV?
A: Most likely! It seems that PIV-I and CIV are just relaxed versions for the current PIV data object, security and access mode requirements. The flexibility built-in to OpenFIPS201 means that it should be fairly easy to create adapted versions to suit non-federal requirements.

### Q: Will OpenFIPS201 be formally accredited?
A: At this stage, the NIST accreditation definition does not distinguish between the PIV applet and the smartcard hardware/operating system that the applet resides on. This causes difficulties because although it is certainly possible to put forward OpenFIPS201 for accreditation on a particular smartcard platform, it would not be valid on any other.
This is something that is being investigated to see what the most appropriate way forward to formally testing/auditing OpenFIPS201 to provide a high level of confidence in the implementation.

### Q: Can I contribute to this project?
A: Yes! Contributions to OpenFIPS201 are welcome, whether they be in the form of code improvements, tests, security audits or even just bug/feature reports. As this project has been developed on behalf of the Commonwealth of Australia, there are some conditions applied by them:
* Any contributions, submissions, suggested amendments or fixes will not be considered for adoption by the Commonwealth of Australia unless they are provided under the MIT license terms, or a similar permissive open source licence which does not place obligations or restrictions on the Commonwealth or subsequent users of the licensed material.
* Changes will only be accepted if they are of sufficient quality and our team reserves the right to reject any submissions that don't meet our quality control processes. 
* This project is intended for use in production and as such, changes that substantially deviate from the PIV standard may not be accepted (we want to keep the code-base clean). You are of course welcome to fork the project if you have grand ideas for a new direction!