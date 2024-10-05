<table>
  <tr>
    <th align="center">Issue</th>
    <th align="center">Resolution</th>
  </tr>
  <tr>
    <td valign="top">
      The NV10USB+ cash collector is not accepting notes
    </td>
    <td valign="top">
      <ol>
        <li>Ensure that your connections are sound (especially if soldering) and connected correctly (note the differences between pin connector numbers and GPIO).</li>
        <li>If you connect the screen (WT32-SC01) to the board with a ribbon (rather than directly), confirm if it is a cross-over cable. Cross-over cables switch the top and bottom rows of connectors. With the pin arrangement of power, the cash collector will power on (which may deceive you), but your SIO commands will fail. NB You can use a cross-over cable with the LNbits board by soldering the connectors to the <b>top</b> instead of the underside (good luck trying to un-solder and re-solder, though!).</li>
        <li>Confirm whether you connect the NV10USB+ to the board using a cross-over cable. If you use a cross-over cable, you must solder the pins to the board's <b>underside</b>.</li>
        <li>Confirm the cable is connected the right way round (power cables are to the right/front of the NV10USB+).</li>
        <li>Ensure the device is not in programming mode (LEDs should be on when powered). Hold the red button for 5 seconds, and the LEDs should be lit at the front. NB They will not be lit if <b>Start state</b> is not enabled either.</li>
        <li>Ensure that the NV10USB+ is set to SIO simple serial. If you double-click the red button, you should get <b>only</b> 7 flashes (refer to page 31 in the <a href="https://github.com/lnbits/fossa/blob/main/docs/NV10%20operations%20manual.pdf">NV10 operations manual</a>). For example, if you get 7-2 flashes, the device has a high-speed baud rate, and the code needs to be updated from 300 to 9600. If you get 7-2-1 flashes, startup is disabled, and you must re-program it using a programming cable. When re-programming using (the rather buggy) ITL Validator Programmer, you should have the following options (paying particular attention to the items in bold):
          <ul>
            <li>Channel Inhibits: None</li>
            <li>Credit card rejection: Off</li>
            <li>Disable After Escrow: Off</li>
            <li>Escrow Timeout: On</li>
            <li><b>High Speed Baud*: Off</b></li>
            <li>Internal Bezel: On</b></li>
            <li><b>PSU Monitor*: On</b></li>
            <li><b>Serial Output Only*: Off</b></li>
            <li><b>Stacker Retry Time*: 0</b></li>
            <li>Start State: On</li>
          </ul>
          <p><img src="https://github.com/user-attachments/assets/95fb53a3-979e-44ed-a08e-db46caff51b1"/></p>
        </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td valign="top">How do I get a programming cable for the NV10USB+?</td>
    <td valign="top">Reach out to sales at <a href="https://www.innovative-technology.com">Innovative Technology</a> (not available online). For some unknown reason, we still needed to purchase a cross-over cable (a <a href="https://www.amazon.co.uk/Sourcingmap%C2%AE-2-54mm-16-Pin-Female-Connector/dp/B00Y20XY2U/">16-pin [8 x 2 row] 2.54-pitch female-to-female ribbon</a>) despite being sent a whole bunch of unneeded cables.</td>
  </tr>

</table>