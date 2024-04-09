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

## First class SpecimenTypes

* In this model, SpecimenType has a many-to-many relationship to DeviceType: a given method of specimen collection (finger stick, nasal swab, etc.) can be used for many device types, and a given device type (Abbott IDNow, for example) may be able to use several types of specimen collection.
* each test now links to a specimen-type/device-type tuple (imaginatively titled "DeviceSpecimenType")
* each facility now has a set of DeviceSpecimenTypes representing the combinations that they employ
* SpecimenType has the collection location code as a secondary value because some public health departments insist on it, even though it's implied by a sufficiently precise specimen type code


## Multiplex devices

We then expanded to support multiplex devices that support multiple diseases. The eng design for this was pretty complicated, but is documented [here](https://docs.google.com/document/d/11QpgPUGDM1HTqHEjae7roeJaynkcJ_15MoQ8jGaTphs/edit#heading=h.gltdn7lhpdmf)

*** A note on our SNOMED codes for positive / negative / inconclusive.
In day-to-day language, we use "positive" to represent a certain result on a device that indicates the device has picked up some sort of biochemical marker related to a disease and "negative" to indicate the inverse. In public health however, more technical terms are used for higher levels of precision. 

There is a technical difference between a test device reporting a _positive_ result and detecting the presence of antibodies. This difference goes back to the CDC's [condition case definitions](https://ndc.services.cdc.gov/), but a TL;DR is that for all diseases, only certain tests can tell conclusively that a patient has a condition. Since SimpleReport deals primarily with rapid tests, most (though not all!) of our test devices can only report presumptive positives / reactive / detected status of a disease (and the corresponding negative counterparts) rather than a strict positive / negative like we use day-to-day. The exception is some of our RT-PCR devices for COVID (there may be others once you're reading this!) that can report strict positives, but generally, our devices technically report detected status and not positive ones.

We represent test status in the backend / in data using [SNOMED browser](https://browser.ihtsdotools.org/?perspective=full&conceptId1=87100004&edition=MAIN/2024-04-01&release=&languages=en&latestRedirect=false), a taxonomy used in public health to map the relationships of a bunch of clinical terms. Where this becomes a engineering issue is that there's a separate SNOMED for positive / detected / presumptive positive / detected (and the corresponding counterparts for negative). In the app as of this writing, we don't differentiate these codes: all "positives" are mapped to detected and negative to "not detected", even when this is technically incorrect.
 
The team determined in April of 2024 ahead of our STI expansion that the simplified use of just the detected code is good enough, since for basically all the rapid STI tests we'd be supporting in our pilot, detected / not detected is the right value. The team is debating how much of this we want to expose to the frontend, since in most cases, users don't care about everything above :)