This style guide is very much a WIP!

# Java

Whenever possible, avoid throwing a generic `Exception` in the method signature, preferring to throw the explicit Exception type.


No:

`private String getUserStatus(UUID id) throws Exception {}`

Yes:

`private String getUserStatus(UUID id) throws IllegalStateException, BadRequestException {}`