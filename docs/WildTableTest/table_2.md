---
title: Table_2
deprecated: false
hidden: false
metadata:
  robots: index
---
## Configuration by Using the Tags Table

Starting from RTDB version 4.1, RTDB_EcOpcClient can be configured by using the Tags table that was introduced to that RTDB version. In older versions, the collected variables could only be configured with the EcCrossRefs table, which is also still available.

The SimpleConfig parameter "DataSources" must be configured (see [General SimpleConfig Settings](#General_SimpleConfig_Settings)), so that the Tags table is used.

Because of its simplicity, the Tags configuration is much easier and allows configuration of new items and even OPC server connections directly from a dialog of the Vtrin user interface (In Vtrin you need to create a list display and define Tag as the source). Vtrin applications can be easily written to automate the population of Tags. (Note: Tags table can **NOT** be populated by other tools than VtrinLib because the RTDBDriver of VtrinLib contains special handling).

The Tags configuration is currently suitable only for straightforward configuration of current value production, and if you need more complex definitions, you may try the mixed Tags/EcCrossRefs-style configuration instead (see chapter [Using Mixed Tags/EcCrossRefs configuration](#Using_Mixed_Tags_EcCrossRefs_configuration)).

### Defining Collected Variables

The following table lists the columns of the Tags table that are relevant for the OPC client communication.

**Table: Item Configuration Table Tags**

| Column | Description |
|--------|-------------|
| <span id="VariableId"></span>VariableId | The result RTDB variable. Current values are produced to this variable. Known defect: The variable name cannot contain a semicolon character. |
| <span id="Id14"></span>Id | The unique Id for the Tag. |
| <span id="DaType14"></span>DaType | Must have value 0/OPC_DA or 4/OPC_UA |
| <span id="DaTypeInternal14"></span>DaTypeInternal | Must have value "0/OPC DA" defines that the OPC client will transport measurements from the child node (see chapter [Support for Hierarchical DatabaseNodes Configuration](#Support_for_Hierarchical_DatabaseNodes_Configuration)). |
| <span id="HdaType14"></span>HdaType | Must have value 0/OPC_HDA |
| <span id="DaPath14"></span>DaPath | The path to the OPC DA item. The interpretation of the path varies according to the DaType setting.<br/><br/>**For DaType = 0/OPC_DA**, the syntax is: `opcda://nodename/progid/{clsid}/ItemId`.<br/><br/>Example: `opcda://ahost/opc.t.1/{91210ec1-58ac-41f9-b840-b39b965076fc}/Test.Item.C1`<br/><br/>The nodename is the network name or IP address where the server resides. This can be empty which means the local computer where the OPC client runs. The ClsId must be present if the nodename is given. To refer to an item in the local computer without ClsId, the syntax is thus: opcda:///progid//ItemId.<br/><br/>The protocol name "opcda" means that the items are read event based by using the OnDataChange callbacks. Other reading mechanisms can be defined by using different protocol names as described below.<br/><br/>Known defect: the value cannot contain a semicolon character. Semicolon is used to delimit the additional settings, as described further. (It may by possible to include a semicolon to ItemId by writing its value in single or double quotes. However, this may change in a future version, for example, if the item name is "example;name" the DaPath would look something like this: opc.tcp//127.0.0.1:12345///"example;name";UaNamespace=http://the.ua.namespace.com/ABC)<br/><br/>If the item name starts with a double or single quotation mark, the name must be written within single or double quotation marks, respectively, e.g. `opc.tcp://127.0.0.1:48020///'"DB341".ET';UaNameSpace=....`<br/><br/>(version info: before 2010-03-27/RTDB 4.2-1 the only supported protocol name was "opcda")<br/><br/>**Protocol Table:**<br/><br/>**opcda** - Event-based by using the OnDataChange callbacks and cyclic refreshes (the refresh cycle can be tuned with RefreshFactor, see chapter [General SimpleConfig Settings](#General_SimpleConfig_Settings))<br/><br/>**opcdacr** - Cyclic synchronous read from cache. The polling cycle is 0.9 times the data rate (can be tuned with CachePollingFactor, see chapter [General SimpleConfig Settings](#General_SimpleConfig_Settings))<br/><br/>**opcdadr** - Cyclic synchronous read from device. The polling cycle is the same as the data rate.<br/><br/>**opcdaar** - Cyclic asynchronous read (from device). The polling cycle is the same as the data rate.<br/><br/>**opcdacb** - Usually the same as "opcda", but it differs if mixed EcCrossRefs / Tags configuration is used (see chapter [Using Mixed Tags/EcCrossRefs configuration](#Using_Mixed_Tags_EcCrossRefs_configuration))<br/><br/>**opcda*** - The protocol name is detected only from the prefix of the name. The actual protocol name can be longer. This causes that a separate OPC group is created. For example "opcdacr1" and "opcdacr2" with data rate of 10000 ms both use cyclic polling from cache with the same cycle and data rate, but separate OPC group is used.<br/><br/>**For DaType = 4/OPC_UA** the syntax is: `opc.tcp://nodename:port/path1/path2/progid/{clsid}/ItemId;UaNamespace=name;UaIdType=s`.<br/><br/>However, progid and `{clsid}` are not needed in UA, so they can be left as empty. Also the starting "/" in `/{ClsId}` can be omitted unless the nodeid starts with `{` or "/".<br/><br/>If the URL contains paths, the slash characters in the path must be escaped with backslash (version info: RTDB 5.0-1/2017-04-06 for URL path support).<br/><br/>Example: opc.tcp://fi8-main:4841///Variable.SYS_CPU0_Time;UaNamespace=http://fi.abb.com/Vtrin<br/><br/>Notice that it may be handy to define the UaUrl part in SimpleConfig setting, in which case the DaPath Syntax syntax is simpler: opc.tcp:///progid//ItemId;UaNamespace=name;UaIdType=s.<br/><br/>See more instructions for this in [Using Mixed Tags/EcCrossRefs configuration](#Using_Mixed_Tags_EcCrossRefs_configuration) chapter below.<br/><br/>The default UaIdType is "s" for string (unless changed in server or group settings), so UaIdType needs to be provided only for non-string Id types.<br/><br/>Notice that the opaque type "b" uses base64 coding, for example: 'opc.tcp://127.0.0.1:48020///ZWZnaA==;UaIdType=b;UaNameSpace=http://www.unifiedautomation.com/DemoServer/'<br/><br/>"progid" value is just some name that can be used if multiple connections to the same OPC UA server is wanted to be configured. If the ProgId is present, the SID name for the connection is nodename_port_progid. If ProgId is not present, the SID name is just nodename_port. (The SID name is just an identifying name for the server connection in the RTDB OPC client. The SID name is present in the diagnostic messages, and also in the name of the Item Report file ("EcOpcClient-ItemReport-sid.txt").<br/><br/>The DaPath has also space for a class id name after the progid. The class id should be left as empty.<br/><br/>The namespace definition can be omitted if a default has been defined in SimpleConfig setting AppName/SID_sid as "NameSpace=name". For example:<br/><br/>insert into SimpleConfig(SectionName,KeyName,StrValue) values('RTDB-EcOpcClient', 'SID_fi8-main_4841', 'UaNamespace=http://fi.abb.com/Vtrin')<br/><br/>See chapter [Using Mixed Tags/EcCrossRefs configuration](#Using_Mixed_Tags_EcCrossRefs_configuration) for information how to determine the sid name to be used in the SimpleConfig KeyName.<br/><br/>(version info: OPC_UA supported in RTDB 4.5)<br/><br/>It is also possible to provide the slash separated OPC UA browse path under the Objects folder in the OPC UA hierarchy. In this case, the special UaIdType value "P" is used. For example:<br/><br/>opc.tcp://127.0.0.1:48020///Demo/Dynamic/Scalar/Int32;UaIdType=P;UaNameSpace=http://www.unifiedautomation.com/DemoServer/<br/><br/>The "namespace" setting for all parts of the browse path must be the same (given with the UaNameSpace setting for the item).<br/><br/>(version info 5.3/2021-12-31 for browse path support) |
| <span id="HdaPath15"></span>HdaPath | The path to the OPC HDA item. The syntax is identical as in DaPath above but it starts with "opchda:".<br/><br/>If both DaPath and HdaPath are defined, the data acquisition works in so called backfilling mode, so that current values are normally done by using OPC DA, and HDA is used only for backfilling.<br/><br/>If only HdaPath is defined, all data transport is done with HDA. Current values are produced from the values that are read with HDA, and HDA is used also for backfilling (similarly as with the DA+HDA configuration).<br/><br/>The backfilling is enabled with the default options by default when Tags is used for HDA configuration. If the backfilling is wanted to be disabled an entry "TOK_IDT=" must be stored to SimpleConfig setting AppName/ GID_sid_gid (or alternatively, the group must be defined with EcCrossRefs definition)<br/><br/>Note: no preprocessing is allowed to be defined for the variables that are produced with HDA (because data is stored both with current value production and also by directly storing to CurrentHistory).<br/><br/>(version info: plain HDA data acquisition and the SimpleConfig GID-setting were implemented to RTDB 4.5. Before 5.3_24.09, using classic OPC HDA path setting together with OPC UA DaPath did not work without a workaround. See release notes of WI#63817 for details) |
| <span id="Activity15"></span>Activity | This must be set to 1/Active to get the measurements collected. If this is set to 0/Inactive, the item is included to the OPC communication without receiving any data. These kinds of items can be used only for performing output. The setting 2/No_communication excludes the item from communication. |
| <span id="DaFrequency15"></span>DaFrequency | The data rate for the communication in milliseconds. |
| <span id="DaDeadband15"></span>DaDeadband | Deadband for the communication as percentage. Generally this should be set to zero. |
| <span id="DataFlowDirection15"></span>DataFlowDirection | 0/in means that the item is read and current values are produced. 1/out means that the item is used only for writing data back to the OPC server (see separate chapter [OPC Write](#OPC_Write) how OPC writing is done). By default, the OPC client uses the event based CommandQueue mechanism for writing. If cyclic writing is wanted instead, the ";CommType=CO" additional definition can be appended to the DaPath. (Version info CommType=CO needs version 5.3/2020-05-23) |
| <span id="CollectorNode15"></span>CollectorNode | This column can be used in hierarchical organization of RTDB databases to select in which computer the item is collected.<br/><br/>If defined (as non-NULL and non-zero), the item is collected only in this database node. The database nodes are defined in the DatabaseNodes table.<br/><br/>Note that if the entry is not defined (is NULL or zero), the item is included to collection.<br/><br/>If the CollectorNode is a child of this node, and DaTypeInternal is defined as "OPC DA", the OPC client collects the measurements from the child node. |
| RedundantDataCollection | If 1, the redundant data collection definition is in use. |
| <span id="CollectorNodeRedundant15"></span>CollectorNodeRedundant | If defined (as non-NULL and non-zero), and RedundantDataCollection is 1, the item is also collected in this database node in addition to the node as defined in CollectorNode. |
| DaTypeRedundant | In the redundant collector node, this DaType setting is used. Notice that the column is not nullable so it is mandatory to set if redundant collection is used. |
| DaPathRedundant | In the redundant collector node, this setting is used instead of the DaPath setting if the value is non-empty. |
| HdaTypeRedundant | In the redundant collector node, this HdaType setting is used. Notice that the column is not nullable so it is mandatory to set if redundant HDA collection is used. |
| HdaPathRedundant | In the redundant collector node, this setting is used instead of the HdaPath setting if the value is non-empty. |

If HDA communication is defined, the result values are written to CurrentHistory. If both DA and HDA communications are specified, the communication runs in so called backfilling mode so that normally the data is read with DA and if there are communication breaks, the breaks are filled by reading the values with HDA protocol. In this case, the RTDB variable must not have any preprocessing defined (the DA items must be in the final engineering units).

### Support for Hierarchical DatabaseNodes Configuration

A hierarchical node configuration can be defined with the DatabaseNodes table. In this configuration there are separate "data collector node" RTDB computers that collect data from the source OPC server near to the original source of data. And then there is a separate Main RTDB system that collects data from the data collector nodes. The contents of the Tags and DatabaseNodes table is identical in each computer and RTDB-EcOpcClient is able to use it to collect data in a hierarchical manner. If the data collector node is included to the DataSources and the DaTypeInternal is "OPC DA" and the communication is not disallowed with CollectFromChildren, the OPC client will collect the variables from its child nodes. In this communication, the OPC item id names are generated dynamically according to the convention of RTDB OPC DA and HDA servers. (Note: in current version the OPC client always takes of Output Tags despite of the DaTypeInternal setting).

To retrieve data from the data collector node, a RTDB OPC DA and HDA Servers must have installed to the local (main) computer with the program id ABB.RtdbOpcDaServer_NAME and ABB.RtdbOpcHdaServer_NAME, where NAME is the name that is used in the name column in DatabaseNodes table. The RTDB OPC DA Server must be configured to accept the LongGuid Variable Item Id format. The RTDB OPC HDA Server must be configured to accept the ShortGuid Variable Item Id format.

The data retrieval from child nodes use DA for normal data transport and HDA for backfill purposes. After a backfill is done, the OPC client produces an entry to HistoryUpdateLog that has a comment value "Backfill:CollectorNode=DC1" where DC1 is the name of the data collector node (as defined in DatabaseNodes.Name). The variable id in the HistoryUpdateLog is empty, denoting that multiple variables where updated.

### OPC Write

When the DataFlowDirection column in Tags table is set to 1/out, the OPC client prepares the variable for writing the current values to the OPC server. The writing of values is event based, and it occurs always when a current value is produced to the variable.

The output triggering is implemented so that when the OPC client reads the configuration in the Tags table, it maintains two attributes of Variables table: ValueChangeReceiver and SendOutputMode. For Output tags, it sets SendOutputMode to 1/Always and ValueChangeReceiver to the process number of the OPC client (usually it is 4 which is the default). When any application produces a current value, the RTDB current value production uses these two attributes in the Variables table and activates the SendOutputRequest for the current value (it is not activated if the current value is invalid after possible current value preprocessing steps). The (possibly) preprocessed current value is sent. However, it is assumed that analog preprocessing is NOT used for the output variables (because of the original requirements of output requests, analog values are back scaled before the value is sent to output).

For Tags with DataFlowDirection "1/in", the OPC client checks that ValueChangeReceiver is not the OPC client itself. If it is, it resets ValueChangeReceiver and SendOutputMode to zero. This means that the same OPC client process can not act as the producer of the current value and the writer of the output controls. Moreover, this means that Tags table can not be used to define reading of the same variable (by some data acquisition link) and outputting it (be same or some other data acquisition link). (This limitation may be removed in a future version).

The application that produces current values to output variables can not assume that the value is always successfully written to the OPC server (and from there to the low level control system for instance). For example, if the OPC client process is not running or the connection to the OPC server is broken, the write may not be possible. If it is essential to know that the writing was successful, the application must verify it by checking the write from some feedback measurement that is provided by the low level control system. If such is not available, another RTDB variable can be defined that reads the written value back from the same OPC item. However, this method is not available if the control system does not allow reading the values from the same item. For example, some control systems reset the written value each time when it has processed it.

The OPC client collects all buffered output values and uses asynchronous write call to perform the writing of the item values to the OPC server. If new values have been requested to be output for the same variable, the OPC client discards the old buffered request. The OPC client waits until the last asynchronous write is ready before sending another asynchronous write for the OPC group (however, the OPC client can be configured also to allow a given number of pending writes, but notice that the OPC specification does not require that OPC servers would allow more than one). The OPC client maintains Component Status information about how many values it has successfully written, and the count of items for which the last write operation to the item failed. (Version info RTDB 4.5).

The CommandQueue based output mechanism supports only the numeric (int and double) and text variables (not arrays).

Instead of the event based CommandQueue mechanism, it is also possible to configure cyclic writes. This can be done by appending ";CommType=CO" to the DaPath. After this, the OPC client will cyclically read the current value of the variable and if it is valid, it will write the value to the OPC server. The DaFrequency defines the cycle. (version info: cyclic output needs version 5.3/2020-05-23).

The output (write) calls are done in the OPC server connection specific thread. The same thread performs also cyclical check of server status and cyclic retry of adding missing items to the communication. If there are delays in these operations, it will cause missed write cycles. Missed write cycles can also be caused if the actual writing in the OPC server takes too long time.

### Using Mixed Tags/EcCrossRefs configuration

If you need the capabilities of server and group configuration not available via Tags configuration, you can define them with EcCrossRefs definitions and use the Tags table only for adding items to them. When the DaPath strings of Tags are processed, the item is added to the server with matching node, progid and clsid. If this server is defined in EcCrossRefs, it is used instead.

When the server is found, and the protocol name "opcda" or "opc.tcp" is used in DaPath, the item is added to the group of the server with matching group parameters frequency (rate) and deadband (band). If other protocol name is used, the name (GID) of the OPC group is used for matching. The group name for Tags has the format "G" + suffix + datarate. In OPC DA, if a nonzero deadband is defined, the "_" + deadband is added to the name (in OPC UA, the deadband is not used in the name, instead the deadband is item specific). The suffix is used if the protocol name is other than opcda or opc.tcp, in which case the name is the protocol name suffix after the "opcda" or "opc.tcp" -prefix plus an underscore. For example if a protocol name "opcdacr1" is used with datarate of 10000 ms and zero deadband, the group name will be "Gcr1_10000".

Note that the automatic generation of server and group objects from Tags define some non-default settings for them. You may need to compare item reports that the group and server parameters do not unexpectedly change if you use manually defined OPCSRV and OPCGRP entries. Note also that if you need OPCSRV definitions need to always define also the OPCSRV definition (because the OPC client parses EcCrossRefs definitions before Tags).

The following are the nondefault OPC server settings used by the Tags configuration:

- BinMask=-1
- DATATYPE=EMPTY
- CVOPTS=1

The following are the nondefault OPC group settings used by the Tags configuration:

- UseAsyncWrite=1
- SkipOldWrites=1
- TOK_IDT= SYS_OPC_OK_sid (for HDA)

The following are the nondefault OPC item settings used by the Tags configuration:

- SetInvalid=1 (for input tags only, unless changed with SimpleConfig TagSetInvalid setting)

Server or group specific settings can also be augmented by using SimpleConfig settings (version info: RTDB 4.5). Server settings can be defined in setting with section name "AppName" and key name "SID_sid ", and group settings with section name "AppName", key name "GID_sid_gid". Example:

```sql
insert into SimpleConfig(SectionName, KeyName, StrValue) values('RTDB-EcOpcClient', 'SID_fi8-main_4841', 'StatusCheckSecs=15')
insert into SimpleConfig(SectionName, KeyName, StrValue) values('RTDB-EcOpcClient', 'GID_fi8-main_4841_G10000', 'UaNameSpace=http://fi.abb.com/Vtrin')
```

If the sid name is longer than 36 characters, the "SID_sid" does not fit to the keyName column of SimpleConfig because its max length is only 40 characters. This can easily occur if the SID name was generated from the Tags configuration. In some cases it is possible to make it shorter if the DaPath uses a fake Program Id part, in which case the program id can just be selected to a shorter value. Also if ProgId is not fake, you can start using fake ProgId by adding also the ClsId part to the DaPath. For example change:

```
opcda:///A.Very.Long.Program.Id//MyOpcItemName
```

to

```
opcda:///ShortId/{THECLSID-OFMY-OPC1-SERV-ER4534534534}/MyOpcItemName
```

If the sid string still is too long, for example because the network node name is so long, such as in DaPath

```
opc.tcp://a.too.long.network.name.com:4841///Variable.RTDB_SECOND_OF_HOUR;UaNamespace=http://fi.abb.com/Vtrin
```

you can use a short SID instead by using only (often a fake) ProgId part in the DaPath, such as:

```
opc.tcp:///R1//Variable.RTDB_SECOND_OF_HOUR;UaNamespace=http://fi.abb.com/Vtrin
```

Notice that now there are three slashes at the beginning, meaning that the node network name is not there. Now define the node name in a separate simpleconfig entry as follows:

```sql
INSERT INTO SimpleConfig(SectionName, KeyName, StrValue) VALUES('RTDB-EcOpcclient', 'SID_R1', 'UaUrl=opc.tcp://a.too.long.network.name.com:4841');
```

Or in the case of classic OPC DA:

```
opcda:///My.OpcServer.With.Too.Long.Name.1//MyItem1
opcda://a.too.long.network.name.com//{52e30da6-f8c3-4257-9714-5ff4b563d935}/MyItem1
```

and using short da paths:

```
opcda:///R1//MyItem1
opcda:///R2//MyItem1
```

and:

```sql
INSERT INTO SimpleConfig(SectionName, KeyName, StrValue) VALUES('RTDB-EcOpcclient', 'SID_R1', 'ProgId=My.OpcServer.With.Too.Long.Name.1');
INSERT INTO SimpleConfig(SectionName, KeyName, StrValue) VALUES('RTDB-EcOpcclient', 'SID_R2', 'Node=a.too.long.network.name.com;ClsId={52e30da6-f8c3-4257-9714-5ff4b563d935}');
```

(version info: this did not work for the Classic OPC servers before 5.3/2024-09-19, see WI#63815 in release notes)

Of course, another solution to a too long network node name is to use a shorter name, and define it in the hosts file of the client computer. However, this will not work with UA where the name must match the name in the server certificate.

The simpleconfig "SID_" setting replaces the setting in Tags or EcCrossrefs if both contain the same keyword (for example, the UaUrl can be thus defined in SimpleConfig, and this is actually the only way to define UaUrl that contain a slash character. The simpleconfig "GID_" setting is not allowed to contain same settings as come from Tags or EcCrossrefs, except for the NEWTS keyword.

To know the correct sid name to be used, the easiest is to look it from the generated item report because the rules how the OPC client generates the sid name from tag are quite complex, but here they are in brief: The ProgId is used as the SID name. If server name is used, it is prefixed with special characters replaced with underscore.

For non-default RTDB_EcOpcClient.exe instances, the application instance name and underscore is prefixed to the sid name, with prefix "RTDB-EcOpc" removed. For example, in case of RTDB_EcOpcClient.exe -proc 104 -app RTDB_EcOpcUA, the sid prefix is "UA_" (do not get confused that in this case the instance name is both present in the SectionName and in the KeyName of the SimpleConfig entry). So the SimpleConfig entry looks something like this in that case:

```sql
INSERT INTO SimpleConfig(SectionName, KeyName, StrValue) VALUES('RTDB-EcOpcUA', 'SID_UA_R1', 'UaUrl=opc.tcp://FI-DB-MAIN-R1.ANKKALINNA.FI.ABB.COM:4841');
```

The Tags configuration gives an internal time class for the groups, and it starts the numbering the time class from 1001. When you define your OPCGRP entries to EcCrossRefs, you should use smaller time class numbers.

If you need special item definitions available only via EcCrossRefs table, you may append them to the DaPath definition after a semicolon. For example ";Index=1".

(version info: before version 4.2-1/2010-03-02, this was available only for the "RemoteId" keywords).

#### Example 1

We want to define a custom CTACS setting (connection thread alive check in seconds) for the server connection that uses the following DaPath in Tags:

```
opcda://10.16.16.113/MetsoAutomation.XDOPCServer3.1/{73FA5150-2E82-11D1-BA51-0020AFFA38BB}/:e:pr:661-GC5304.P5:av
```

The following OPCSRV definition can now added to EcCrossrefs:

```sql
INSERT INTO eccrossrefs (ProcNumber, TimeClass, OrderBy, CommType, LocalId, RemoteId) VALUES(
415, 0, 0, 'OPCSRV', 
'SID=KA5_10.16.16.113_MetsoAutomation.XDOPCServer3.1;CTACS=960;BinMask=-1;DataType=EMPTY;CVOPTS=1', 
'node=10.16.16.113;ClsId={73FA5150-2E82-11D1-BA51-0020AFFA38BB};ProgId=MetsoAutomation.XDOPCServer3.1');
```

Note that both ClsId and ProgId need to be defined because they both were present in the Tags definition, even though the ProgId is not used at all when ClsId is present. Because ProgId is not used, you can even use a fake ProgId (both in Tags and EcCrossRefs) to make the generated SID name shorter. The SID name that is used in the EcCrossRefs can actually be any name (needs to be unique within the RTDB database because the item report file names use the SID name). In the above example, the same SID name was used that RTDB_EcOpcClient generates from the DaPath definition of Tags.

In the above example, a separate RTDB_EcOpcClient service instance has been installed (see chapter Running the Service Programs how to install separate service instances) that uses the RTDB process number 415. Remember that when separate instances are used, SimpleConfig/DataSources definition needs to be added for each instance, for example:

```sql
INSERT INTO SimpleConfig(SectionName, KeyName, StrValue) VALUES('RTDB-EcOpcKA5', 'DataSources', 'opcda://10.16.16.113/MetsoAutomation.XDOPCServer3.1/{73FA5150-2E82-11D1-BA51-0020AFFA38BB}')
```

Assuming that the application name RTDB-EcOpcKA5 was used in the service installation.

#### Example 2

We have a very large amount of items and the OPC server has some limitation how many items one group and have. A simple solution could be to use slightly different data rates or deadbands in the Tag definition, but it is also possible to define another group with identical parameters. The protocol name in the DaPath is then used to decide to which group the item belongs. Now we need to define an OPCGRP entry to EcCrossRefs. However, when OPCGRP entries are used an OPCSRC entry must also be defined for it first (otherwise the OPCGRP does not recognize to which OPCSRV it belongs, even if it has been defined in Tags, because RTDB_EcOpcClient parses the EcCrossRefs configuration before parting the Tags configuration).

```sql
-- Insert the OPCSRV entry (see example above)
INSERT INTO eccrossrefs (..., CommType, ...) VALUES(..., 'OPCSRV', ...)

-- Insert the OPCGRP entry
INSERT INTO EcCrossRefs(ProcNumber, TimeClass, CommType, LocalId, RemoteId) VALUES(415, 1, 'OPCGRP', 'GID=Gcb1_10000', 'rate=10000;SID=KA5_10.16.16.113_MetsoAutomation.XDOPCServer3.1')
```

Items to this group can now be added by using the following DaPath:

```
opcdacb1://10.16.16.113/MetsoAutomation.XDOPCServer3.1/{73FA5150-2E82-11D1-BA51-0020AFFA38BB}/:e:pr:661-GC5304.P5:av
```

(and datarate 10000 and deadband zero)

### STATUS_IDT example

This is an example where a tag uses a STATUS_IDT and STATUS_OK definition. By this way, the validity of the measurement is read from another measurement. Both items should be in the same OPC group (i.e. the same DaFrequency), and it also relies something about the atomicity how the OPC server provides the values. In this example, the measurement is an array type (type 20 = array of float).

This SQL script is for the VtrinLib ODBC Driver. To execute it in an installed RTDB 5.0 or later environment, use the command `praox %app_vtrinlib_dsn% -script a.sql`, where SQL commands have been copied to the file a.sql.

```sql
insert into Tag(ProposedName, DaType, Activity, DaFrequency, Type, MaxArrayLength, VariableLengthArray, TargetHistory, DaPath) values('TST_Array',       0, 1, 10000, 20, 100, 1, 195, 'opcda:///opc.t.1/TST_Array;status_idt=TST_ArrayStatus;STATUS_OK=x==0');
insert into Tag(ProposedName, DaType, Activity, DaFrequency, Type,                                                     DaPath) values('TST_ArrayStatus', 0, 1, 10000, 1,               'opcda:///opc.t.1/TST_ArrayStatus');
```

It is also possible to use the measurement itself as the status item. However, if the measurement is an array type, only one selected element in the array can be used. The following example will set the current value as invalid if the first element has value zero:

```sql
insert into Tag(ProposedName, DaType, Activity, DaFrequency, Type, MaxArrayLength, VariableLengthArray, TargetHistory, DaPath) values('TST_Array',       0, 1, 10000, 20, 100, 1, 195, 'opcda:///opc.t.1/TST_Array;status_idt=TST_ArrayStatus;STATUS_OK=x!=0');
insert into Tag(ProposedName, DaType, Activity, DaFrequency, Type,                                                     DaPath) values('TST_ArrayStatus', 0, 1, 10000, 1,               'opcda:///opc.t.1/TST_Array;Index=1');
```

Notice that the STATUS_OK expression is now "x!=0" and the "Index=1" definition selects the array element, and the OPC item for the TST_ArrayStatus tag is same as for TST_Array.