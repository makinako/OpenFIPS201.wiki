Although the PIV standard defines commands to write data objects, generate asymmetric keys and change PIN values, it does not define any administrative mechanism to inject key values manually. This is always necessary for symmetric keys (such as 9B and optionally 9E), but only required for asymmetric keys (9A, 9C, 9D, 9E and retired keys) if they have been generated off-card (i.e. inside a HSM).

OpenFIPS201 supports key injection to address this need, as well as securely configuring default PIN/PUK values.
