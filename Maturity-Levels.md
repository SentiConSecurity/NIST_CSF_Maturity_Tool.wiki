
From the beginning, one of the biggest issues with the CSF is understanding the level of the intended control's maturity. Back in 2014, when I developed the initial version of this tool, there was no formal way to monitor and manage a control's maturity.

However, even with the publication of the four official NIST CSF Maturity Levels, using them in a modern enterprise leaves much open to interpretation and a lot to be desired.

This tool was designed to leverage the Capability Maturity Model developed by the Carnegie Mellon Software Engineering Institute (SEI) [SEI-CMM](https://sei.cmu.edu). Since many enterprises use this model as a base to measure general information technology maturity, measuring an enterprise's security maturity on the same scale provides a clear apples-to-apples comparison.

That being said, every enterprise is different, so having the ability to adjust maturity levels to match the IT teams is crucial.

The basic presumptions built into the tool are more around security Standards of Good Practice than any specific enterprise requirement. you can and _should_ adjust them to suit your individual needs.

*****

Maturity Level | Expectation of Policy Maturity Level | Expectation of Process Maturity Level
:---: | :---: | :---
Level 1 - `Initial` | Policy or standard does not exist or is not formally approved by management. | Standard process does not exist.
Level 2 - `Repeatable` | Policy or standard exists, but has not been reviewed in more than 2 years | Ad-hoc process exists and is done informally.
Level 3 - `Defined` | Policy and standard exist with formal management approval. Policy exceptions are documented and approved and occur less than 5% of the time. | Formal process exists and is documented. Evidence can be provided for most activities. Less than 10% exceptions.
Level 4 - `Managed` | Policy and standards exist with formal management approval. Policy exceptions are documented and approved and occur less than 3% of the time. | Formal process exists and is documented. Evidence can be provided for all activities and detailed metrics of the process are captured and reported. A minimal target for metrics has been established. Less than 5% of process exceptions occur with minimal reoccurring exceptions.
Level 5 - `Optimizing` | Policy and standards exists with formal management approval. Policy exceptions are documented and approved and occur less than 0.5% of the time. | Formal process exists and is documented. Evidence can be provided for all activities and detailed metrics of the process are captured and reported.  Minimal targets for metrics have been established and continually improving. Less than 1% of process exceptions occur.

