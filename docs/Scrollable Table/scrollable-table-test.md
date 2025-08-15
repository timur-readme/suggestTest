---
title: Scrollable Table Test
deprecated: false
hidden: false
metadata:
  robots: index
---
<HTMLBlock>{`
<table style="table-layout: fixed; width: 840px; display: block; overflow-x: auto; white-space: nowrap; min-width: 100%;">
  <thead>
    <tr>
      <th style="text-align: left; width: 203px;">livenessType</th>
      <th style="text-align: left; width: 165px;">livenessMethod</th>
			<th style="text-align: left; width: 135px;">supportAction</th>
      <th style="text-align: left; width: 330px;">defaultConfiguration</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: left;">DISTANT_NEAR_ACTION</td>
      <td style="text-align: left;">Distant Near Action Liveness Detection</td>
      <td style="text-align: left;">
        1.open mouth <br />
        2.blink eye
      </td>
      <td style="text-align: left;">
        The default set performs a mouth-opening or eye-blinking action after the Distant Near Liveness Detection process.
      </td>
    </tr>
    <tr>
      <td style="text-align: left;">DISTANT_NEAR</td>
      <td style="text-align: left;">Distant Near Liveness Detection</td>
			<td style="text-align: left;"></td>
      <td style="text-align: left;">same with LD SDK v3.6.0 or LD H5 v6.2.5.</td>
    </tr>
    <tr>
      <td style="text-align: left;">ACTION</td>
      <td style="text-align: left;">Action Liveness Detection</td>
      <td style="text-align: left;">
        1.open mouth <br />
        2.blink eye <br />
        3.yaw head
      </td>
      <td style="text-align: left;">
        The default set is to perform an eye-blinking and head-yawing or a head-yawing and an eye-blinking action.
      </td>
    </tr>
    <tr>
      <td style="text-align: left;">SILENT</td>
      <td style="text-align: left;">Silent Liveness Detection</td>
			<td style="text-align: left;"></td>
      <td style="text-align: left;">same with LIVENESS_DETECTION_MOTION_FREE_IN.</td>
      
    </tr>
  </tbody>
</table>
`}</HTMLBlock>

<HTMLBlock>{`
<table style="table-layout: fixed; width: 1100px; display: block; overflow-x: auto; white-space: nowrap; min-width: 100%;">
  <thead>
    <tr>
      <th style="text-align: left; width: 180px;">livenessType</th>
      <th style="text-align: left; width: 165px;">livenessMethod</th>
      <th style="text-align: left; width: 135px;">supportAction</th>
      <th style="text-align: left; width: 250px;">defaultConfiguration</th>
      <th style="text-align: left; width: 180px;">FlowCategory Group</th>
      <th style="text-align: left; width: 190px;">Images Captured in Liveness</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: left;">DISTANT_NEAR_ACTION</td>
      <td style="text-align: left;">Distant Near Action Liveness Detection</td>
      <td style="text-align: left;">
        1.open mouth <br />
        2.blink eye
      </td>
      <td style="text-align: left;">
        The default set performs a mouth-opening or eye-blinking action after the Distant Near Liveness Detection process.
      </td>
      <td style="text-align: left;">DISTANT_NEAR_ACTION</td>
      <td style="text-align: left;">an silentImage</td>
    </tr>
    <tr>
      <td style="text-align: left;">DISTANT_NEAR</td>
      <td style="text-align: left;">Distant Near Liveness Detection</td>
      <td style="text-align: left;"></td>
      <td style="text-align: left;">same with LD SDK v3.6.0 or LD H5 v6.2.5.</td>
      <td style="text-align: left;"></td>
      <td style="text-align: left;">an farImage and an closeImage</td>
    </tr>
    <tr>
      <td style="text-align: left;">ACTION</td>
      <td style="text-align: left;">Action Liveness Detection</td>
      <td style="text-align: left;">
        1.open mouth <br />
        2.blink eye <br />
        3.yaw head
      </td>
      <td style="text-align: left;">
        The default set is to perform an eye-blinking and head-yawing or a head-yawing and an eye-blinking action.
      </td>
      <td style="text-align: left;">ACTION</td>
      <td style="text-align: left;">an silentImage</td>
    </tr>
    <tr>
      <td style="text-align: left;">SILENT</td>
      <td style="text-align: left;">Silent Liveness Detection</td>
      <td style="text-align: left;"></td>
      <td style="text-align: left;">same with LIVENESS_DETECTION_MOTION_FREE_IN.</td>
      <td style="text-align: left;">DISTANT_NEAR_ACTION</td>
      <td style="text-align: left;">an farImage and an closeImage</td>
    </tr>
  </tbody>
</table>
`}</HTMLBlock>