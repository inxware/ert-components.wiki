<!DOCTYPE html>
<html lang="en">

<head>
  <!-- Place the style sheet in the same directory as the help.html for each component, or in any directory up to 3 levels above help.html -->
  <LINK REL=StyleSheet HREF="iabStyle.css" TYPE="text/css">
  <LINK REL=StyleSheet HREF="../iabStyle.css" TYPE="text/css">
  <LINK REL=StyleSheet HREF="../../iabStyle.css" TYPE="text/css">
  <LINK REL=StyleSheet HREF="../../../iabStyle.css" TYPE="text/css">
</head>

<body>
  <div class="page_container">
    <div id="toc_container">
      <span class="toc_span">Peripherals\Serial\UART Config</span>
      <span class="toc_span_items"><a href="#description">Description &darr;</a></span>
      <span class="toc_span_items"><a href="#parameters">Parameters &darr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!-- General Description -->
    <p class="component">
      <strong>UART Config</strong> function block for configuring UART settings.
    </p>

    <!-- Description -->
    <div class="section_heading">
      <span id="description" class="toc_span">Description</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#parameters">Parameters &darr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>
    <ul>
      <li><strong>Short Description:</strong> uart_config</li>
      <li><strong>Long Description:</strong> uart_config function block for configuring UART settings.</li>
      <li><strong>Menu Path:</strong> Peripherals > Serial > UART Config</li>
    </ul>

    <!-- Parameters -->
    <div class="section_heading">
      <span id="parameters" class="toc_span">Parameters</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#description">Description &uarr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>
    <table class="table">
      <tr>
        <th>Name</th><th>Type</th><th>Default</th><th>Description</th>
      </tr>
      <tr>
        <td>Port</td>
        <td>I</td>
        <td>0</td>
        <td>UART port</td>
      </tr>
      <tr>
        <td>Baud</td>
        <td>I</td>
        <td>115200</td>
        <td>Baud rate of the UART</td>
      </tr>
      <tr>
        <td>Data Length</td>
        <td>I</td>
        <td>8</td>
        <td>UART data length</td>
      </tr>
      <tr>
        <td>Parity</td>
        <td>I</td>
        <td>0</td>
        <td>Parity of UART</td>
      </tr>
      <tr>
        <td>Stop bits</td>
        <td>I</td>
        <td>0</td>
        <td>UART stop bit count</td>
      </tr>
      <tr>
        <td>Hardware Control</td>
        <td>B</td>
        <td>0</td>
        <td>Whether to enable hardware control of UART</td>
      </tr>
    </table>

    <!-- Ports -->
    <div class="section_heading">
      <span id="ports" class="toc_span">Ports</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#description">Description &uarr;</a></div>
      <div class="toc_span_items"><a href="#parameters">Parameters &uarr;</a></div>
    </div>
    <table class="table">
      <tr>
        <th>Port</th><th>Type</th><th>Description</th>
      </tr>
      <!-- Input Ports -->
      <tr>
        <td class="portsEvent">Set</td>
        <td>StartPort</td>
        <td>Input event to set UART configuration.</td>
      </tr>
      <tr>
        <td class="portsData">Baudrate</td>
        <td>InputPort</td>
        <td>Baud rate for UART.</td>
      </tr>
      <tr>
        <td class="portsData">Stop Bits</td>
        <td>InputPort</td>
        <td>Number of stop bits.</td>
      </tr>
      <tr>
        <td class="portsData">Parity</td>
        <td>InputPort</td>
        <td>Parity setting for UART.</td>
      </tr>
      <tr>
        <td class="portsData">Data Length</td>
        <td>InputPort</td>
        <td>Length of data bits.</td>
      </tr>
      <tr>
        <td class="portsData">HW Ctrl</td>
        <td>InputPort</td>
        <td>Hardware flow control setting.</td>
      </tr>

      <!-- Output Ports -->
      <tr>
        <td class="portsData">Errno</td>
        <td>OutputPort</td>
        <td>Error number output from UART configuration.</td>
      </tr>
    </table>

    <!-- Miscellaneous -->
    <div class="section_heading">
      <span id="misc" class="toc_span">Misc</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &uarr;</a></div>
      <div class="toc_span_items"><a href="#parameters">Parameters &uarr;</a></div>
    </div>
    <table>
      <tr class="fsm_row">
        <td style="width:90px;">
          <b>State Machine</b>
        </td>
        <td colspan=5>
          None
        </td>
      </tr>
      <tr>
        <td class="heading-cell">
          <b>Toolbox</b>
        </td>
        <td>
          Peripherals/Serial/UART Config/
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