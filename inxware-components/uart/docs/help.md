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
      <span class="toc_span">Peripherals\Serial\UART Function Block</span>
      <span class="toc_span_items"><a href="#description">Description &darr;</a></span>
      <span class="toc_span_items"><a href="#function">Parameters &darr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class="component">
      <strong>UART</strong> manages the UART transceiving interface that is configured by the UART Config function block.
    </p>

    <!--Description-->
    <div class="section_heading">
      <span id="description" class="toc_span">Description</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#function">Parameters &darr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>
    <ul>
      <li><strong>Short Description:</strong> UART transceiving interface</li>
      <li><strong>Long Description:</strong> Manages the UART transceiving interface configured by the UART Config function block.</li>
      <li><strong>Menu Path:</strong> Peripherals > Serial > UART</li>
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
        <th>Type</th>
        <th>Default</th>
        <th>Description</th>
      </tr>
      <tr>
        <td>GPIO Switch</td>
        <td>I</td>
        <td>0</td>
        <td>Configures the GPIO switch for UART communication.</td>
      </tr>
      <tr>
        <td>RS485</td>
        <td>B</td>
        <td>0</td>
        <td>Enables or disables RS485 mode for UART communication.</td>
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
      <!-- Input Ports -->
      <tr>
        <td class="portsEvent">start</td>
        <td>StartPort</td>
        <td>Input event to start UART communication.</td>
      </tr>
      <tr>
        <td class="portsData">port</td>
        <td>InputPort</td>
        <td>UART port number.</td>
      </tr>
      <tr>
        <td class="portsEvent">close</td>
        <td>StartPort</td>
        <td>Input event to close UART communication.</td>
      </tr>
      <tr>
        <td class="portsEvent">send</td>
        <td>StartPort</td>
        <td>Input event to send data.</td>
      </tr>
      <tr>
        <td class="portsData">data</td>
        <td>InputPort</td>
        <td>Data to be sent over UART.</td>
      </tr>
      <tr>
        <td class="portsData">size</td>
        <td>InputPort</td>
        <td>Size of the data to be sent.</td>
      </tr>

      <!-- Output Ports -->
      <tr>
        <td class="portsData">OK</td>
        <td>OutputPort</td>
        <td>Status output indicating success.</td>
      </tr>
      <tr>
        <td class="portsEvent">closed</td>
        <td>FinishPort</td>
        <td>Event indicating UART communication is closed.</td>
      </tr>
      <tr>
        <td class="portsData">error</td>
        <td>OutputPort</td>
        <td>Error code output.</td>
      </tr>
      <tr>
        <td class="portsEvent">received</td>
        <td>FinishPort</td>
        <td>Event indicating data was received.</td>
      </tr>
      <tr>
        <td class="portsData">data</td>
        <td>OutputPort</td>
        <td>Data received from UART.</td>
      </tr>
      <tr>
        <td class="portsData">size</td>
        <td>OutputPort</td>
        <td>Size of the received data.</td>
      </tr>
      <tr>
        <td class="portsData">errno</td>
        <td>OutputPort</td>
        <td>Error number output.</td>
      </tr>
      <tr>
        <td class="portsData">OK</td>
        <td>OutputPort</td>
        <td>Indicates successful execution of the operation.</td>
      </tr>
      <tr>
        <td class="portsData">error</td>
        <td>OutputPort</td>
        <td>Indicates an error occurred during the operation.</td>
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
          core/peripherals/serial/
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