## Install AAPS
Build from [andyrozman/AndroidAPS](https://github.com/andyrozman/AndroidAPS), branch medtronic_andy. (I will post tags as "releases" come out). Follow instructions [here](https://github.com/andyrozman/RileyLinkAAPS/wiki/Test-instructions---Medtronic). **Important is that you enable engineering mode.**

## "Releases"
This are not really releases, but I wanted to tag when I give version for testers to test, so that you don't test with functionalities not ready yet (I use this branch for development).

[MDT_0.1](https://github.com/andyrozman/AndroidAPS/releases/tag/MDT_0.1)
What is working: - TBR
         - Bolus
         - Getting statuses: Remaining Insulin, Remaing power, Pump Time
         - Checking settings on pump and compare with AAPS configuration
If you don't change anything on the pump it should run from AAPS, but at the moment we cannot get status from pump or any changes done there

[MDT_0.2](https://github.com/andyrozman/AndroidAPS/releases/tag/MDT_0.2)
Same as MDT 0.1, only with added support for RileyLink v2