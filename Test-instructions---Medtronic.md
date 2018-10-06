Nothing so far, when app is working, people can do tests with this app, real testing with AAPS will start at later time. 

When there is something to test it will be added here. After we have done Milestone 1 (10.6.2018), we can start with testing with this App. I will add test tasks here then.

## Requirement for testing
- RileyLink device with correct firmware (for 900 Mhz) - This is default shipped firmware, so it should work Out-Of-The-Box
- Compatible pump:
    - 512/712
    - 515/715
    - 522/722
    - 523/723 (firmware 2.4A or lower)
    - 554/754 EU (firmware 2.6A or lower)
    - 554/754 CA (firmware 2.7A or lower)


## How to prepare your pump and software
- Set Max Basal on your Pump to your "max basal entry in your STD profile" * 4 (if you want to have 400% TBR as max). This number must be under 35 (as you can see in pump). Set the same number in Medtronic configuration.
- Set Max Bolus from your Pump to Medtronic configuration (max is 25).
- Set profile to STD. This will be the only profile we will use.
- Set TBR type to Absolute (not Percent)
- Set correct profile pattern for STD on your Pump (needs to be the same as on NS or AAPS)
- **Enable engineering mode on AAPS (This will make Medtronic option visible in Pumps)** Here are [instructions](https://androidaps.readthedocs.io/en/latest/EN/Installing-AndroidAPS/Update-to-new-version.html?highlight=engineering%20mode).


## Important note
- You must not use CGMS with pump you use for AAPS


