# Testing with App

How to prepare:
1. Go into MainApp.java and set your frequency for pump
2. Build App and run it from Studio on Android
3. Configure settings (RileyLink and Pump settings)
4. Stop App
5. Run again from Studio (it should connect to RileyLink)
6. On first screen click on "Wake and Tune" button. This should tune the frequency (folow in Logcat Tab)
7. Click on last button (Show AAPS Cmd)
8. On this screen you can test all the commands, after you have tested, just write in the table. As many poeple as can test the better... So Just write name and status of test (Ok, Failed (and why it failed).

## List of commands

| Group         |      Command        | x12 | x15 | x22 | x23 | x53 | x54  | 
|---------------|---------------------|-----|-----|-----|-----|------|-----|
| Bolus         | Set Bolus           |     |  OK |     |     |      |     |
|               | Cancel Bolus (NI-2) |     |     |     |     |      |     |
|               | Get Bolus (NI)      |     |     |     |     |      |     |    
| TBR           | Set TBR             |     |  OK |     |     |      |     |
|               | Cancel TBR          |     |     |     |     |      |     |
|               | Get TBR             |     |     |     |     |      |     |     
| Base/Status   | Get Model           |     |     |     |     |      |     |
|               | Get Time            |     |     |     |     |      |     |
|               | Get Settings        |     |     |     |     |      |     |     
|               | Get Power (?)       |     |     |     |     |      |     |
|               | Get Remaining insulin |     |     |     |     |      |     |
|               | Status suspended (NI) |     |     |     |     |      |     |
| Basal Profile | Get Basal Profile   |     |     |     |     |      |     |
|               | Set Basal Profile (NI-2)   |     |     |     |     |      |
| History       | Read History (WIP)  |     |     |     |     |      |     |
| Ext. Bolus    | Ext. Bolus (NI)     |     |     |     |     |      |     |
| Ext. Bolus    | Cancel Ext. Bolus (NI-2)  |     |     |     |     |      |     |
|               | Status Ext. Bolus (NI)  |     |     |     |     |      |     |

NI-2 - Not implemented (not supported by Pump)

NI - Not implemented

NW - Not working

? - Not fully implemented

WIP - Work in Progress