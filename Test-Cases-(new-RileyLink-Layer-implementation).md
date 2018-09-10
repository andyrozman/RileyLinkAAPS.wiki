This is test page to test all commands again, since we made several changes when we added support for RileyLink 2.x. Whole code was changed, which is why we need everything retested. All pumps marked for example x12, that means either 512 or 712...

## List of commands

| Group         |      Command        | x12 (RL1) | x12 (RL2) | x15 (RL1)| x15 (RL2) | x22 (RL1)| x22 (RL2) | x23 (RL1) | x23 (RL2) |  x54 (RL1)  | x54 (RL2) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Tester        |                     |  | |  |  |  |  |
| Bolus         | Set Bolus           |     | OK  |  OK |  OK | Fixed by #39  | OK | OK |
| TBR           | Set TBR             |     |  OK  |  OK | OK fixed (58fa245) | OK  | OK |
|               | Cancel TBR          |     |  OK |  OK |  OK | OK  | OK |
|               | Get TBR             |     |  OK |  OK |  OK | OK  | OK |     
| Base/Status   | Get Model           |     |  OK |  OK |  OK | OK  | OK |
|               | Get Time            |     |  OK |  OK |  OK | OK  | OK |
|               | Get Settings        |     |  OK |  OK | OK fixed (#49) | OK | OK |     
|               | Get Power           |     |  OK |  OK | OK | OK | OK | 
|               | Get Remaining insulin |     |  OK |  OK | OK |  OK - fixed (#41) | OK |
| Basal Profile | Get Basal Profile   |     | OK |  OK | OK fixed #40 #51 |  Ok - fixed (#40) | OK |
|               | Set Basal Profile (NI-2)   |     |     |     |     |      |
| History       | Read History (WIP)  |     |     |     |     |      |
| Ext. Bolus    | Ext. Bolus (NI)     |     |     |     |     |      |
| Configuration | Read Config         |     |     |  OK |     |      | |
