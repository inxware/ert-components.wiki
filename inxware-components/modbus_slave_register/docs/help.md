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
      <span class="toc_span">Peripherals\MODBUS Client\Slave Register Function Block</span>
      <span class="toc_span_items"><a href="#description">Description &darr;</a></span>
      <span class="toc_span_items"><a href="#function">Parameters &darr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class="component">
      <strong>Slave Register</strong> handles the slave register configuration for the MODBUS protocol.
    </p>

    <!--Description-->
    <div class="section_heading">
      <span id="description" class="toc_span">Description</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#function">Parameters &darr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>
    <ul>
      <li><strong>Short Description:</strong> Slave register for the MODBUS protocol.</li>
      <li><strong>Long Description:</strong> Configures and manages slave registers for the MODBUS protocol, supporting different types of registers.</li>
      <li><strong>Menu Path:</strong> Peripherals > MODBUS Client > Slave Register</li>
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
        <td>register_type</td>
        <td>ERT1_ID = 1</td>
        <td>The type of the register. Can be Input, Coil, Discrete, or Holding.</td>
      </tr>
      <tr>
        <td>address</td>
        <td>ERT1_ID = 2</td>
        <td>The register address to be written.</td>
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
        <td class="portsEvent">set</td>
        <td>StartPort</td>
        <td>Event to set the value of a slave register.</td>
      </tr>
      <tr>
        <td class="portsData">data</td>
        <td>InputPort</td>
        <td>Data input for the register value.</td>
      </tr>
      <tr>
        <td class="portsEvent">get</td>
        <td>FinishPort</td>
        <td>Event to get the value from a slave register.</td>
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
