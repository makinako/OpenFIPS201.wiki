
# Development Goals

It's development goals are:
* **Simplicity and Readability** - The code is designed to be clean and as close an interpretation of the document as possible, using the document terms wherever possible.
* **Flexibility** - The file system, access control rules and applet behaviour are all configured from a single class before compilation, allowing for strict compliance to PIV or to allow for additional data objects or security requirements (PIV-I or CIV for example).
* **Backwards Compatible** - The target JavaCard Runtime Environment (JCRE) is 2.2.2, allowing for compatibility with as many hardware platforms as possible.
* **Production Quality** - The project aims to be of a quality that can be used directly in a production environment and (eventually) be submitted for certification.
* **Low Memory Footprint** - Although the file system itself is capable of taking up enormous amounts of EEPROM, the applet itself is designed to reduce the EEPROM and RAM footprint. Data Object arrays are only allocated when first written to and the APDU buffer is used where possible for intermediate operations.

# Development Environment

# Hardware Platform Requirements
- JCRE Requirements
- Cryptographic Primitives

# Applet Configuration
Described in the other section

# Applet Build Process
