---
title: Table_3
deprecated: false
hidden: false
metadata:
  robots: index
---
## Configuration by Using the DataAccessEvent Table

The collection of UPC UA and OPC classic A&E events are defined with the DataAccessEvent table. (Version info: RTDB 5.1/2017-10-10 for OPC UA,  RTDB 5.3/2020-03-26 for OPC classic A&E)

The following table lists the columns of the DataAccessEvent table that are relevant for the OPC client communication.

<div id="DataAccessEventTable">
  <strong>Table: DataAccessEvent table.</strong>
</div>

<Table>
  <thead>
    <tr>
      <th>
        Column
      </th>
      <th>
        Description
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        Id
      </td>
      <td>
        A GUID that identifies the row entry. Use any convenient GUID generated for storing the value. The OPC client does not currently use the Id for anything.
      </td>
    </tr>
    <tr>
      <td>
        Name
      </td>
      <td>
        A name that identifies the row entry. The OPC client uses the Name only for diagnostic purposes (if the entry has errors, the name is included to the MessageLog message)
      </td>
    </tr>
    <tr>
      <td>
        OwnerComponent
      </td>
      <td>
        <div>
          The value must be zero, meaning that it is the OPC client process who is responsible to handle the entry. However, notice that the SimpleConfig/DataSources setting must be set as "*" or as the opc server Url in order that the OPC client handles the entry.  If the OPC client recognizes the entry but sees that it does not belong to this instance, it emits a MessageLog message: "Number of DataAccessEvent not configured to this service instance skipped:"
        </div>
      </td>
    </tr>
    <tr>
      <td>
        Filter
      </td>
      <td>
        Filter definition string. The OPC client does not yet support this and should be left as empty.
      </td>
    </tr>
    <tr>
      <td>
        Options
      </td>
      <td>
        <div>
          Optional definitions for the event collection and storing in format Keyword=Value;Keyword=Value.
          <br/><br/>
          The following keywords can be used for OPC UA:
          <br/>
          Buftim = defines the buffering time in seconds (the default is 10). For OPC UA this defines the publish interval of the subscription.
          <br/><br/>
          Fields = defines the source and target fields (see the corresponding "UaFields" EcCrossRefs definition of the item). The default value contains all possible standard event attribute collections currently supported by the OPC client. (See the list of them in the UaFields documentation linked above)
          <br/><br/>
          If there are unknown keywords, the OPC client will emit a MessageLog warning "Unknown DataAccessEvent options ignored".
          <br/><br/>
          For OPC classic A&E, the keywords corresponding to the LocalId and RemoteId keywords of EcCrossRefs OPCAES can be used. (version info: RTDB 5.3/2020-03-26, before that the options string was ignored for classic OPC A & E configuration)
        </div>
      </td>
    </tr>
    <tr>
      <td>
        AccessPath
      </td>
      <td>
        <div>
          The OPC server url and OPC item id, and possible other item specific settings. The handling identical as in the DaPath setting in case of Tags or AccessPath setting in case of DataAccessSources. For example: "opc.tcp://127.0.0.1:8841[///2253;UaQueueSize=100;UaIdType=i;UaNameSpace=http://opcfoundation.org/UA/ ///2253;UaQueueSize=100;UaIdType=i;UaNameSpace=http://opcfoundation.org/UA/]".
          <br/><br/>
          The format for classic OPC A&E is:
          <br/><br/>
          "opcda://node/progid/{"{clsid}"}/"
          <br/><br/>
          Notice the trailing slash. Also notice that the protocol name is "opcda" which corresponds to the classic OPC, even that now the server is an A&E server and not a data access server.
          <br/><br/>
          If the server is in the local node, the node name and clsid not needed, in which case the format looks like: "opcda:///progid/"
          <br/><br/>
          The ProgId is the COM program id of the server. The clsid is the COM class id of the server.
          <br/><br/>
          (version info: RTDB 5.3/2020-03-26 for classic OPC A&E, before that the definition could be used but a SimpleVonfig SID setting DA=0 was needed also)
        </div>
      </td>
    </tr>
    <tr>
      <td>
        Target
      </td>
      <td>
        <div>
          A comma separated list of target database tables (supported values: OpcEventLog,EquipmentEventLog) to where to store the events. The default is "EquipmentEventLog".
          <br/>
          For classic OPC A&E, also the setting "EventLog" is accepted (version info 5.3/2020-05-09 for also classic OPC A&E support).
        </div>
      </td>
    </tr>
  </tbody>
</Table>

When the DataAccessEvent is used for configuration, the OPC client generates a logical UA group for subscribing the monitored items. The group name appears with name such as "S10000_OE" in the diagnostic messages and Item Report (the "10000" is the buffer time (i.e. the publish interval) in milliseconds, and "O and E" characters indicate the set of selected target tables (OpcEventLog and EquipmentEventLog).

An example SQL insert command that defines one entry for OPC UA:

```sql
insert into DataAccessEvent(Id, Name, OwnerComponent, Filter, Options, AccessPath, Target) values('e213bbe9-8879-4856-b2dd-7903c2d8d166', 'OpcUAEvents1', 0, '', 'buftim=2;Attrs=*', 'opc.tcp://127.0.0.1:4841///2253;UaQueueSize=100;UaIdType=i;UaNameSpace=http://opcfoundation.org/UA/', 'OpcEventLog,EquipmentEventLog')
```

An example SQL insert command that defines one entry for classic OPC A&E:

```sql
insert into DataAccessEvent(Id, Name, OwnerComponent, Filter, Options, AccessPath, Target) values('098988d4-2933-46f6-a3de-00a4754f4ccb', 'ClassicAE1', 0, '', 'buftim=2;AREAS=AREA1', 'opcda:///TST.AE.1/', 'EventLog,OpcEventLog')
```