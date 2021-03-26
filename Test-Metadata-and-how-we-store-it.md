# What is test metadata?

The data that tells us about the test that was conducted, beyond the raw "positive, negative, inconclusive" result data. Specifically, though not necessarily exhaustively:

* the type of device (or the specific device) on which the test was run
* the type of specimen that was collected to run the test, including where it was taken from
* the name of the actual biochemical assay being run
* the class of biochemical marker being assayed (e.g. antigen/antibody/RNA)
* the disease being diagnosed by the test

We currently store all of this, implicitly or explicitly, in the DeviceType object.

And that's why we need a wiki page to explain it.

# SimpleReport Data Model Evolution

## Original Data Model: most things are implicit, the DeviceType owns everything else

* the type of device on which the test was run is a first-class object. It is identified by its make and model _(this is a thing some of us misunderstood because we were confused about the different taxonomy codes that exist)_
* the type of specimen is implicit: it is always a nasal swab
* the identity of the actual biochemical assay being run, as described by its [LOINC code](https://www.cdc.gov/csels/dls/sars-cov-2-livd-codes.html), is a property of the device type (each device type can only one be used to record one assay in this configuration)
* the class of biochemical marker being assayed is implicit in the LOINC code, but we assumed everything was an antigen test (this was close to correct)
* the disease being diagnosed is in all cases COVID-19

## Next: swab types and assay names sneak in

* As an intermediate step before making specimen types fully functional, we added a "swab type" field to DeviceType, allowing each DeviceType to have its own swab type, but still requiring all users of the same type of device to be using the same type of swab
* In order to enable printing with an assay name instead of a LOINC code, we implemented a ghastly shim that provides all the human-readable names that go along with the LOINC codes that are currently active in production

## Coming soon: first class SpecimenTypes

* In this model, SpecimenType has a many-to-many relationship to DeviceType: a given method of specimen collection (finger stick, nasal swab, etc.) can be used for many device types, and a given device type (Abbott IDNow, for example) may be able to use several types of specimen collection.
* each test now links to a specimen-type/device-type tuple (imaginatively titled "DeviceSpecimenType")
* each facility now has a set of DeviceSpecimenTypes representing the combinations that they employ
* SpecimenType has the collection location code as a secondary value because some public health departments insist on it, even though it's implied by a sufficiently precise specimen type code


## And in the end...

What we would need to make this a fully configurable multi-disease system is a couple of steps beyond:

* assay type needs to become a database-managed entity, so that the information currently stored in the TestDescription shim in the graphql layer can be extended to more test types
* AssayType would need a many-to-one relationship to "Condition" (or "Disease" if you want a scarier-sounding but less ambiguous entity title)
* Each DeviceType would then have a many-to-many relationship with AssayType, indicating which tests (for which diseases) are capable of being carried out using this type of device.
* The queue would then be either separated by or filterable by disease, and your options for which device you were using would depend which disease you were trying to detect.


