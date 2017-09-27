
# OpenFIPS201 ![License](https://img.shields.io/github/license/simpeg/simpeg.svg)
An open source implementation of the card application for the NIST Personal Identity Verification standard as specified by FIPS PUB 201-2.

## What is FIPS PUB 201-2
Straight from the horses mouth:
>This Standard specifies the architecture and technical requirements for a common identification standard
for Federal employees and contractors. The overall goal is to achieve appropriate security assurance for
multiple applications by efficiently verifying the claimed identity of individuals seeking physical access
to Federally controlled government facilities and logical access to government information systems.

While FIPS PUB 201-2 lays out the overall architecture, requirements and procedures, the technical architecture of the data model, card application and off-card interface (middleware) are described in NIST SP800-73-4.

## The goals of this project
This project aims to be a straight-forward reference implementation of the card application as specified in NIST SP800-73-4. 
It's development goals are:
* **Simplicity and Readability** - The code is designed to be clean and as close an interpretation of the document as possible, using the document terms wherever possible.
* **Flexibility** - The file system, access control rules and applet behaviour are all configured from a single class before compilation, allowing for strict compliance to PIV or to allow for additional data objects or security requirements (PIV-I or CIV for example).
* **Backwards Compatible** - The target JavaCard Runtime Environment (JCRE) is 2.2.2, allowing for compatibility with as many hardware platforms as possible.

## Getting Started
* [[I want to use OpenFIPS201 in my environment|Usage]]
* [[I am a developer and want to get coding!|Development]]
* [[I want to learn more about Personal Identity Verification|Resources]]
* [[I want to see a list of tasks, bugs, ideas, etc|Project]]
* [[Frequently Asked Questions|FAQ]]

