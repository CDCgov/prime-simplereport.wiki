Below is a compilation of resources for how SimpleReport handles our FHIR conversion. Thrown together quite quickly for sharing purposes with someone with domain knowledge, so apologies if there isn't much context! We may go back and flesh this out further if there's a need.

Boban did a great tech talk about our FHIR implementation itself which is [recorded here](https://drive.google.com/drive/folders/1lw_TqFnxSfRyZ-09OxDpHYF9ux7vP-Zd). [Slides for the talk are here](https://docs.google.com/presentation/d/14wN-c_MxTQ_wxZnTllbSxGH13PxQHXq8cY2DSTfSouU/edit). The slides have other resources for how we take the HL7 standards as implemented by ReportStream and consume them in code.

Good PR's to start with are 
- [This one that seeds the initial FHIR infra code and implements a person <> patient mapping](https://github.com/CDCgov/prime-simplereport/pull/4842)
- This one that implements [the bulk upload CSV --> FHIR conversion](https://github.com/CDCgov/prime-simplereport/pull/5511/files)
- [This one that refactors some of the initial implementation to be more extendable](https://github.com/CDCgov/prime-simplereport/pull/5674/files)

