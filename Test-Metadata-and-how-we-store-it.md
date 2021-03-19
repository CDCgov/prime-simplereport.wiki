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

## Cut to the chase

What we would need to make this a fully configurable multi-disease system. 

## LOL Ben hasn't filled this in yet.

Make him do that.