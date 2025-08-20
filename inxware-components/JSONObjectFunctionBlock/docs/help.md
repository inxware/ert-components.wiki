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
        <span class="toc_span">JSON Object</span>
        <span class="toc_span_items"><a href="#description">Description &darr;</a></span>
        <span class="toc_span_items"><a href="#parameters">Parameters &darr;</a></span>
        <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class="component">
      This function block allows JSON data to be loaded and queried using the JSONpath format. Up to 8 queries can be requested at one step and 8 different outputs are produced. <br> 
      If a single value is returned then the {} is not included in the JSONpath checker returns.
    </p>

    <!--Parameters-->
    <div class="section_heading">
      <span id="parameters" class="toc_span">Parameters</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#description">Description &uarr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>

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
        <td class="ports">reset</td>
        <td>StartPort</td>
        <td>Resets the JSON object state.</td>
      </tr>
      <tr>
        <td class="ports">read</td>
        <td>StartPort</td>
        <td>Reads data into the JSON object.</td>
      </tr>
      <tr>
        <td class="ports">query</td>
        <td>StartPort</td>
        <td>Performs a query on the JSON object.</td>
      </tr>
      <!-- Input Ports -->
      <tr>
        <td class="ports">data[read]</td>
        <td>InputPort</td>
        <td>Data input for reading JSON content.</td>
      </tr>
      <tr>
        <td class="ports">path1</td>
        <td>InputPort</td>
        <td>First query path input.</td>
      </tr>
      <tr>
        <td class="ports">path2</td>
        <td>InputPort</td>
        <td>Second query path input.</td>
      </tr>
      <tr>
        <td class="ports">path3</td>
        <td>InputPort</td>
        <td>Third query path input.</td>
      </tr>
      <tr>
        <td class="ports">path4</td>
        <td>InputPort</td>
        <td>Fourth query path input.</td>
      </tr>
      <tr>
        <td class="ports">path5</td>
        <td>InputPort</td>
        <td>Fifth query path input.</td>
      </tr>
      <tr>
        <td class="ports">path6</td>
        <td>InputPort</td>
        <td>Sixth query path input.</td>
      </tr>
      <tr>
        <td class="ports">path7</td>
        <td>InputPort</td>
        <td>Seventh query path input.</td>
      </tr>
      <tr>
        <td class="ports">path8</td>
        <td>InputPort</td>
        <td>Eighth query path input.</td>
      </tr>
      <!-- Output Ports -->
      <tr>
        <td class="ports">result1</td>
        <td>OutputPort</td>
        <td>First query result output.</td>
      </tr>
      <tr>
        <td class="ports">result2</td>
        <td>OutputPort</td>
        <td>Second query result output.</td>
      </tr>
      <tr>
        <td class="ports">result3</td>
        <td>OutputPort</td>
        <td>Third query result output.</td>
      </tr>
      <tr>
        <td class="ports">result4</td>
        <td>OutputPort</td>
        <td>Fourth query result output.</td>
      </tr>
      <tr>
        <td class="ports">result5</td>
        <td>OutputPort</td>
        <td>Fifth query result output.</td>
      </tr>
      <tr>
        <td class="ports">result6</td>
        <td>OutputPort</td>
        <td>Sixth query result output.</td>
      </tr>
      <tr>
        <td class="ports">result7</td>
        <td>OutputPort</td>
        <td>Seventh query result output.</td>
      </tr>
      <tr>
        <td class="ports">result8</td>
        <td>OutputPort</td>
        <td>Eighth query result output.</td>
      </tr>
      <tr>
        <td class="ports">error</td>
        <td>FinishPort</td>
        <td>Indicates an error during the process.</td>
      </tr>
      <tr>
        <td class="ports">--[read]</td>
        <td>FinishPort</td>
        <td>Indicates completion of reading process.</td>
      </tr>
      <tr>
        <td class="ports">--[reset]</td>
        <td>FinishPort</td>
        <td>Indicates completion of reset process.</td>
      </tr>
      <tr>
        <td class="ports">--[query]</td>
        <td>FinishPort</td>
        <td>Indicates completion of query process.</td>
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
          Data Utilities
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