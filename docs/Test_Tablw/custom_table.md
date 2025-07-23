---
title: Custom_table
deprecated: false
hidden: false
metadata:
  robots: index
---
<HTMLBlock>{`
<table>
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Type</th>
                    <th>Parameters</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td class="param-name">table-name</td>
                    <td class="param-type">varchar</td>
                    <td class="param-desc">
                        The name of the (physical) table or a comma separated list of table names.
                    </td>
                </tr>
                <tr>
                    <td class="param-name">flags-string</td>
                    <td class="param-type">varchar</td>
                    <td class="param-desc">
                        A string of format <span class="code">"Keyword=Value;..."</span>.
                        <ul>
                            <li><span class="code">"ENABLEINSERTEVENTS=1"</span> or <span class="code">"ENABLEINSERTEVENTS=0"</span> enables or disables insert events.</li>
                            <li><span class="code">"TableEvents=60"</span> enables the core event log (a non-zero parameter value is needed for this).</li>
                            <li><span class="code">"TableEvents=0"</span> disables core event logging.</li>
                            <li><span class="code">"TMTDisable=1"</span> disables table modification time update. Value 0 enables it again.</li>
                            <li><span class="code">"EventIndex=IndexName"</span> defines this (unique) index to be the index that is used to identify insert events. The same index should always be used as the primary index, event index (and sorting index) should be explicitly defined as this index.</li>
                            <li><span class="code">"SetMask=N"</span> or <span class="code">"ClearMask=N"</span> sets or clears the given bits in the table flags (requires admin privileges).</li>
                            <li><span class="code">"IgnoreFileNotFound=1"</span> if the table name in table name does not exist, it is not an error.</li>
                        </ul>
                        For details, see the on-line documentation of the C++ class <span class="link">RTDB::C_CoreTable</span>.
                        <div class="version-info">
                            (Version info: TMTDisable, SetMask and ClearMask require RTDB 4.2-2 / 2010-06-15)
                        </div>
                    </td>
                </tr>
            </tbody>
        </table>
`}</HTMLBlock>