<!DOCTYPE html>
<html lang="en">

<head>
  <!--place style sheet in the same directory as the help.html for each component, or in any directory up to 3 levels above help.html-->
  <LINK REL=StyleSheet HREF="iabStyle.css" TYPE="text/css">
  <LINK REL=StyleSheet HREF="../iabStyle.css" TYPE="text/css">
  <LINK REL=StyleSheet HREF="../../iabStyle.css" TYPE="text/css">
  <LINK REL=StyleSheet HREF="../../../iabStyle.css" TYPE="text/css">
</head>

<body>
  <div class="page_container">
    <div id="toc_container">
      <span class="toc_span">Peripherals\MODBUS Client\Modbus Config Function Block</span>
      <span class="toc_span_items"><a href="#description">Description &darr;</a></span>
      <span class="toc_span_items"><a href="#function">Parameters &darr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class="component">
      <strong>Modbus Config</strong> is used to configure the MODBUS-RT interface.
    </p>

    <!--Description-->
    <div class="section_heading">
      <span id="description" class="toc_span">Description</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#function">Parameters &darr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>
    <ul>
      <li><strong>Short Description:</strong> MODBUS-RT config</li>
      <li><strong>Long Description:</strong> Configuration for MODBUS-RT client interface settings.</li>
      <li><strong>Menu Path:</strong> Peripherals > MODBUS Client > Modbus Config</li>
    </ul>

    <!--Parameters-->
    <div class="section_heading">
      <span id="function" class="toc_span">Parameters</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#description">Description &uarr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>
    <table class="table">
      <tr>
        <th>Name</th>
        <th>ID</th>
        <th>Description</th>
      </tr>
      <tr>
        <td>bus_id</td>
        <td>ERT1_ID = 1</td>
        <td>Bus ID for the MODBUS communication.</td>
      </tr>
      <tr>
        <td>master</td>
        <td>ERT1_ID = 2</td>
        <td>Whether MODBUS is in Master mode.</td>
      </tr>
      <tr>
        <td>data_mode</td>
        <td>ERT1_ID = 3</td>
        <td>Whether MODBUS is in RTU, ASCII or TCP/IP mode. 0 if RTU, 1 if ASCII, 2 if TCP/IP.</td>
      </tr>
      <tr>
        <td>port_id</td>
        <td>ERT1_ID = 4</td>
        <td>The port ID of the MODBUS interface.</td>
      </tr>
      <tr>
        <td>ip</td>
        <td>ERT1_ID = 5</td>
        <td>The target IP if in TCP/IP mode.</td>
      </tr>
      <tr>
        <td>cert</td>
        <td>ERT1_ID = 6</td>
        <td>The certificate filename of the MODBUS TCP/IP communication.</td>
      </tr>
    </table>

    <!--Ports-->
    <div class="section_heading">
      <span id="ports" class="toc_span">Ports</span>
      <span class="toc_span_items"><a href="#toc_container">Top &uarr;</a></span>
      <span class="toc_span_items"><a href="#description">Description &uarr;</a></span>
      <span class="toc_span_items"><a href="#function">Parameters &uarr;</a></span>
    </div>
    <table class="table">
      <tr>
        <th>Port</th><th>Type</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsEvent">Enable</td>
        <td>Event</td>
        <td>Enable the MODBUS configuration.</td>
      </tr>
      <tr>
        <td class="portsEvent">Disable</td>
        <td>Event</td>
        <td>Disable the MODBUS configuration.</td>
      </tr>
      <tr>
        <td class="portsEvent">IP</td>
        <td>Data</td>
        <td>IP address input for MODBUS configuration.</td>
      </tr>
      <tr>
        <td class="portsEvent">Port</td>
        <td>Data</td>
        <td>Port number input for MODBUS configuration.</td>
      </tr>
      <tr>
        <td class="portsEvent">Cert</td>
        <td>Data</td>
        <td>Certificate input for secure communication.</td>
      </tr>
      <tr>
        <td class="portsEvent">Bus_ID</td>
        <td>Data</td>
        <td>Bus ID input for MODBUS communication.</td>
      </tr>
      <tr>
        <td class="portsEvent">Errno</td>
        <td>Data</td>
        <td>Error number output from MODBUS operations.</td>
      </tr>
    </table>

    <!--Miscellaneous-->
    <div class="section_heading">
      <span id="misc" class="toc_span">Misc</span>
      <span class="toc_span_items"><a href="#toc_container">Top &uarr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &uarr;</a></span>
      <span class="toc_span_items"><a href="#function">Parameters &uarr;</a></span>
    </div>
    <table>
      <tr class="fsm_row">
        <td style="width:90px;">
          <b>State Machine</b>
        </td>
        <td colspan=5>
          N/A
        </td>
      </tr>
      <tr>
        <td class="heading-cell">
          <b>Toolbox</b>
        </td>
        <td>
          core/peripherals/modbus/
        </td>
        <td class="heading-cell">
          <b>Version</b>
        </td>
        <td>
          v1.0
        </td>
      </tr>
      <tr>
        <td class="heading-cell">
          <b>Licence Type</b>
        </td>
        <td>
          MPL2.0
        </td>
        <td class="heading-cell">
          <b>Component Supplier</b>
        </td>
        <td>
          <a href="http://www.inx-systems.net" target="_blank">inx ltd.</a>
        </td>
      </tr>
      <tr>
        <td class="heading-cell">
          <b>Minimum DCC</b>
        </td>
        <td>A0000</td>
        <td class="heading-cell">
          <b>Profiles</b>
        </td>
        <td>
          All.
        </td>
      </tr>
    </table>
  </div>
</body>

</html>