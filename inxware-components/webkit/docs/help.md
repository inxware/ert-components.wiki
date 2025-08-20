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
        <span class="toc_span">Languages\JavaScript</span>
        <span class="toc_span_items"><a href="#description">Description &darr;</a></span>
        <span class="toc_span_items"><a href="#parameters">Parameters &darr;</a></span>
        <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class="component">
      Run JavaScript and Render HTML is a function block that loads plain JavaScript or HTML with JavaScript and runs functions.
    </p>

    <!--Parameters-->
    <div class="section_heading">
      <span id="parameters" class="toc_span">Parameters</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#description">Description &uarr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>
    <table class="table">
      <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Default</th>
        <th>Min</th>
        <th>Max</th>
        <th>Description</th>
      </tr>
      <tr>
        <td>Widget Tag</td>
        <td>WT</td>
        <td>widget</td>
        <td>0</td>
        <td>0</td>
        <td>Widget Tag</td>
      </tr>
      <tr>
        <td>Widget Group</td>
        <td>ST</td>
        <td>default</td>
        <td>0</td>
        <td>0</td>
        <td>Widget Group</td>
      </tr>
      <tr>
        <td>ScriptURL</td>
        <td>S</td>
        <td></td>
        <td>0</td>
        <td>0</td>
        <td>Direct data or URL to HTML or JavaScript</td>
      </tr>
      <tr>
        <td>Data</td>
        <td>B</td>
        <td>1</td>
        <td>N/A</td>
        <td>N/A</td>
        <td>Use URL data as content</td>
      </tr>
      <tr>
        <td>Function</td>
        <td>S</td>
        <td>JSmain</td>
        <td>0</td>
        <td>0</td>
        <td>Default function to run if not specified</td>
      </tr>
      <tr>
        <td>BaseURL</td>
        <td>S</td>
        <td></td>
        <td>0</td>
        <td>0</td>
        <td>This is the base URL that would be used for cross-domain checking (if enabled)</td>
      </tr>
    </table>

    <!--Ports-->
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
      <!-- Start Ports -->
      <tr>
        <td class="ports">LoadScript</td>
        <td>StartPort</td>
        <td>Initiates loading of JavaScript or HTML content.</td>
      </tr>
      <tr>
        <td class="ports">Run</td>
        <td>StartPort</td>
        <td>Runs a specified JavaScript function.</td>
      </tr>
      <tr>
        <td class="ports">UnLoad</td>
        <td>StartPort</td>
        <td>Unloads all currently loaded scripts or content.</td>
      </tr>
      <tr>
        <td class="ports">Show</td>
        <td>StartPort</td>
        <td>Sets the component to visible state.</td>
      </tr>
      <tr>
        <td class="ports">Hide</td>
        <td>StartPort</td>
        <td>Sets the component to invisible state.</td>
      </tr>
      <!-- Input Ports -->
      <tr>
        <td class="ports">ScriptURL</td>
        <td>InputPort</td>
        <td>URL or direct data input for the script or content to be loaded.</td>
      </tr>
      <tr>
        <td class="ports">Function</td>
        <td>InputPort</td>
        <td>Specifies the JavaScript function to be executed.</td>
      </tr>
      <tr>
        <td class="ports">jsonIN</td>
        <td>InputPort</td>
        <td>JSON input data for the JavaScript function.</td>
      </tr>
      <tr>
        <td class="ports">BaseURL</td>
        <td>InputPort</td>
        <td>Base URL for cross-domain checks.</td>
      </tr>
      <!-- Output Ports -->
      <tr>
        <td class="ports">jsonOUT</td>
        <td>OutputPort</td>
        <td>JSON output data after the JavaScript function is executed.</td>
      </tr>
      <!-- Finish Ports -->
      <tr>
        <td class="ports">Loaded</td>
        <td>FinishPort</td>
        <td>Indicates completion of script or content loading.</td>
      </tr>
      <tr>
        <td class="ports">Complete</td>
        <td>FinishPort</td>
        <td>Indicates completion of JavaScript function execution.</td>
      </tr>
      <tr>
        <td class="ports">Unloaded</td>
        <td>FinishPort</td>
        <td>Indicates all scripts or content have been unloaded.</td>
      </tr>
      <tr>
        <td class="ports">Visible Set</td>
        <td>FinishPort</td>
        <td>Indicates the component is set to visible.</td>
      </tr>
      <tr>
        <td class="ports">Invisible Set</td>
        <td>FinishPort</td>
        <td>Indicates the component is set to invisible.</td>
      </tr>
    </table>

    <!--Miscellaneous-->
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
          Languages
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