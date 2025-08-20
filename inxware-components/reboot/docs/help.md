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
      <span class="toc_span">System\Host OS\Reboot Function Block</span>
      <span class="toc_span_items"><a href="#description">Description &darr;</a></span>
      <span class="toc_span_items"><a href="#function">Parameters &darr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!-- General Description -->
    <p class="component">
      <strong>Reboot</strong> triggers a reboot of the device. It provides a simple mechanism to initiate a system reboot, which can be useful for applying updates, resolving system issues, or resetting the environment. This function block is essential in scenarios where remote or automated reboot capabilities are required for maintaining system uptime and reliability.
    </p>

    <!-- Description -->
    <div class="section_heading">
      <span id="description" class="toc_span">Description</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#function">Parameters &darr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>
    <ul>
      <li><strong>Short Description:</strong> Reboot the device</li>
      <li><strong>Long Description:</strong> Initiates a controlled reboot of the device, ensuring that any pending operations are properly terminated before restarting. This is crucial for maintaining the integrity of system files and settings.</li>
      <li><strong>Menu Path:</strong> System > Host OS > Reboot</li>
    </ul>

    <!-- Parameters -->
    <div class="section_heading">
      <span id="function" class="toc_span">Parameters</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#description">Description &uarr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>

    <!-- Ports -->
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
        <td class="portsEvent">reboot</td>
        <td>StartPort</td>
        <td>Event to trigger the reboot process.</td>
      </tr>
      <tr>
        <td class="portsEvent">done</td>
        <td>FinishPort</td>
        <td>Event triggered after the reboot is completed.</td>
      </tr>
    </table>

    <!-- Miscellaneous -->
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
          core/system/hostos/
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