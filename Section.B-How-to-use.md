> **Warning**: Changes are not real time and take some time to synchronize with the server, so don't rush to see results after you make changes. If nothing changes within 5 seconds, check the notification in the "UniSequence" in the bottom left corner to see the cause of the error. Usually, the inability to change state has something to do with the network, and trying again will fix the problem.


## Change the status of crew

If you have correctly configured the plugin according to the above guidelines, you can select from the list the state you want to assign to the unit by left-clicking in the SEQ/STS field.

![image](https://github.com/Ericple/VATPRC-UniSequence/assets/13230558/3932fa8a-de12-4325-bcd9-db7e8035a7e4)

## Reorder the crews

Right-clicking in the SEQ/STS field will allow a string value to be entered. This value allows <callsign> / -1.
Entering a callsign will move the order of the group you are currently operating to the front of the group corresponding to the callsign you entered. If you type "-1", then this action will move the unit to the top of the unit of the same state.

![image](https://github.com/Ericple/VATPRC-UniSequence/assets/13230558/6ac55af7-2b0c-4bfa-83ce-24031af758cc)

This action will move the sort (06) of CES6938 to the front of CSH9106. After successful operation, the SEQ/STS column of CSH9106 will become "06+PUSH" and CES6938 will become "05+PUSH".👇👇👇

![F2QF1)HCEVX8W~L@GQVS$~B](https://github.com/Ericple/VATPRC-UniSequence/assets/13230558/5777cbad-200b-4e69-ab53-a0242ff3c51e)
