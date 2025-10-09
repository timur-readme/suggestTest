---
title: WildTable
deprecated: false
hidden: false
metadata:
  robots: index
---
## CommandQueue or TimedTasks commands

The OPC client can be controlled by sending messages via CommandQueue mechanism. The same commands can also be defined to be executed cyclically by using TimedTasks definitions. All commands have the format "Verb=value;Keyword=Value;...".

### Table: OPC Client CommandQueue Commands

| Command | Description |
| :--- | :--- |
| **DoOutput** | Activate write of one item value to OPC server. The command uses the syntax of the RTDB M_SendOutputRequest mechanism. |
| **DevRead**<br/>**CacheRead**<br/>**AsychRead**<br/>**Refresh**<br/>**BackFillCheck**<br/>**CacheRefresh** | These four verbs activate the corresponding read operation to a group. Give the timeclass as the value. For example "CacheRead=101". (Note that instead of using these the polling should usually be defined with the "Polling" definition of the group as described in Table OPC Group definitions in table ECCrossRefs)<br/><br/>(Version info: CacheRefresh was introduced to 4.2-3 / 2011-08-09) |
| **CalibrateClock** | If a time source has been defined, instructs the OPC client to calibrate the computer's clock now (using this special feature of the OPC client is discouraged, NTP synchronization should be used instead) |
| **Get_Engineering_Group=n** | Activates reading of engineering data for the time class n. |
| **Get_Engineering; Sid=Name** | Activate reading of engineering data for all server connections of only for the one with the given sid. |
| **ItemReport; Sid=name** | Activate generation of Item Report for all or for the given Sid (see chapter Troubleshooting) |
| **ItemLog; Sid=Name; Item=Name; Gid=Name** | Change the item logging for the specified or all items (see chapter Troubleshooting). |
| **SidCmd=Cmd;**<br/>**Sid=Name** | (For testing purposes.) |
| **RetryMissingItems;Sid=Name;** | Asks the OPC client to retry to add to group the items that failed to add last time (for the given or for all servers). This is usable if RetryMissingItems setting has been set to zero in the group definition (see Table OPC Group definitions in table ECCrossRefs) |
| **Comment** | Ignores the command |
| **Restart** | Re-initializes the whole program (however, does not restart the actual process, See chapter General Configuration) |
| **GetConf; Get_Engineering=1** | Ask the OPC client to re-read the cross reference information (See chapter General Configuration). If Get_Engineering=1 is included, asks the OPC client to read also engineering data for the added items (if GEM has been defined, see Table OPC Group definitions in table ECCrossRefs)).<br/><br/>(Version info: before version 2008-10-17, if new OPCSRV entries were added, they were not taken into use and a messagelog message "Using new servers NYI" was displayed) |
| **ShowAliveCheck** | Ask the OPC client to display information to MessageLog and to DiagLog what is the reason for a stuck OPC server connection<br/><br/>(see chapter Troubleshooting). |