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
        <span class="toc_span">Data Utilities\Num\Map Int</span>
        <span class="toc_span_items"><a href="#description">Description &darr;</a></span>
        <span class="toc_span_items"><a href="#parameters">Parameters &darr;</a></span>
        <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class="component">
      <strong>Map Int</strong> is an integer mapping function that maps input integer values to output integer values based on a predefined map.
    </p>

    <!--Description-->
    <div class="section_heading">
      <span id="description" class="toc_span">Description</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#parameters">Parameters &darr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>
    <ul>
      <li><strong>Short Description:</strong> Integer mapping function.</li>
      <li><strong>Long Description:</strong> Maps input integer values to output integer values based on a predefined map, supporting up to 30 key-value pairs.</li>
      <li><strong>Menu Path:</strong> Data Utilities > Num > Map Int</li>
    </ul>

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
        <td>not found</td>
        <td>I</td>
        <td>0</td>
        <td>-2147483648</td>
        <td>2147483647</td>
        <td>Key not found value.</td>
      </tr>
      <tr>
        <td>map</td>
        <td>S</td>
        <td>""</td>
        <td>N/A</td>
        <td>N/A</td>
        <td>Define the integers map.</td>
      </tr>
      <tr>
        <td>indexed</td>
        <td>B</td>
        <td>0</td>
        <td>0</td>
        <td>1</td>
        <td>Enable mapping port to port.</td>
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
      <tr>
        <td class="portsEvent">i</td>
        <td>StartPort</td>
        <td>Trigger input to start the mapping process.</td>
      </tr>
      <tr>
        <td class="portsEvent">o</td>
        <td>FinishPort</td>
        <td>Finish event triggered when mapping process is complete.</td>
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
