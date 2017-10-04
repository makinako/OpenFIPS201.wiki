### Q: What doesn't this implementation do?
A: This revision has a number of optional components left out:
* There is no support for any of the Elliptic Curve cryptographic mechanisms
* The above exclusion means that Secure Messaging or Virtual Contact Interface is also not implemented
* Although the biometric data objects exist, there is no support for biometric On-Card Comparison
* Derived credentials

### Q: When will VCI and/or Secure Messaging be implemented?
A: It is planned, however anyone who wants to contribute support for this earlier would be welcome! 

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
A: Yes! Contributions to OpenFIPS201 are welcome, with the following conditions:
- Any submissions of source code or other intellectual property to OpenFIPS201 must be released under the MIT license
- Changes will only be accepted if they are of sufficient quality and our team reserves the right to reject any submissions that don't meet our quality control processes. 