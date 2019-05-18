# Medtronic Pumps

# WORK IN PROGRESS NOT COMPLETE YET

This software is part of a DIY artificial pancreas solution and is not a product, but requires YOU to read, learn and understand the system including how to use it. It is not something that does all your diabetes management for you but allows you to improve your diabetes and your quality of life, if you’re willing to put in the time required. Don’t rush into it, but allow yourself time to learn. You alone are responsible for what you do with it.

***

## Hardware and software requirements
- **Phone:** Medtronic driver should work with any phone supporting BLE
- **RileyLink/Gnarl:** For communication with Pump you need device that converts BT commands from Phone into RF commands that Pump understands. Device that does is called RileyLink (you can get it here [getrileylink.org](https://getrileylink.org/)). You need stable version of device, which is for older models firmware 0.9 (older versions might not work correctly) or for newer models 2.2 (there are options to upgrade available on RL site). If you are feeling adventurous you can also try Gnarl ([here](https://github.com/ecc1/gnarl)), which is sort-of RileyLink-clone.  
- **Pump:** Driver works only with following models and firmware versions:
    - 512/712
    - 515/715
    - 522/722
    - 523/723 (firmware 2.4A or lower)
    - 554/754 EU release (firmware 2.6A or lower)
    - 554/754 Canada release (firmware 2.7A or lower)

## Configuration of the pump
- Enable remote mode on Pump (Utilities -> Remote Options, Select Yes, and on next screen do Add ID and add dummy id (111111 or something). You need to at least one ID on that Remote IDs list. This options might look differently on different model of pump. This step is important, because when set, Pump will listen more often for remote communication
- Set Max Basal on your Pump to your "max basal entry in your STD profile" * 4 (if you want to have 400% TBR as max). This number must be under 35 (as you can see in pump).
- Set Max Bolus on your Pump (max is 25)
- Set profile to STD. This will be the only profile we will use.
- Set TBR type to Absolute (not Percent)
 

## Configuration of Phone/AndroidAPS
- **Do not pair RileyLink with your Phone.** If you paired your RileyLink, then AndroidAPS won't be able to find it in configuration.
- Disable Auto-rotate on your phone (on some devices Auto-rotate restarts BT sessions, which is not something we would want).
- You can configure pump in AndroidAPS two ways: 
1. Use of Wizard (on new install)
2. Directly In Config tab (Medtronic)

If you do new install you will be thrown into wizard. Sometimes if your BT connection is not working fully, you might not be able to complete configuration. In such case select Virtual pump and after wizard is finished, you can go with option 2.

You need to set following items:
- Pump Serial Number: You can find that on back side, entry SN. You need to get only number, your serial is 6 numbers
- **Pump Type**: Which pump type you have. 
- Pump Frequency: According to pump frequency there were two versions of Medtronic pump made:
    - for US & Canada, frequency used is 916 Mhz
    - for Worldwide, frequency used is 868 Mhz
- **Max Bolus on Pump** (in an hour): This needs to be set to same as on the pump. It limits how much insulin you can Bolus. If you go over this, Bolus won't be set and error will be returned. Max that can be used is 25, please set correct value for yourself here so that you don't overdose.
- **Max Basal on Pump** (in an hour): This needs to be set to same as on the pump. It limits how much basal you can get in an hour. So for example, if you want to have max TBR set to 500% and highest of your Basal patterns is 1.5 U, then you would need to set Max Basal to at least 7.5.
- Delay before Bolus is started (s): This is delay before bolus is sent to pump, so that you change your mind and cancel it. Canceling bolus when bolus is running is not supported by Pump (if you want to stop bolus when running, you have to suspend pump and then resume).

Medtronic Encoding:
Hardware 4b6b Encoding
Software

RileyLink Configuration:

 










Set Max Bolus from your Pump to Medtronic configuration (max is 25).






Do not pair RileyLink with your Phone. If you paired your RL, then AAPS won't be able to find it in configuration.
It might happen that Wizard won't work for you. If this is the case select Virtual Pump and finish the wizard, and when you are out of wizard, go to Config Builder, select Medtronic and configure
Serial number is located on back side of your pump (SN). You need to add only numbers from that SN (6 digits).
When pump shows Low Battery, all the communication will stop.



## Important notes


## CGMS
At this moment Medtronic CGMS is NOT supported (support for it is planned soon)

