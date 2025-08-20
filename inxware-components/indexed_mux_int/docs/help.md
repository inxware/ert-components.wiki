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
        <span class="toc_span">Indexed Mux Int</span>
        <span class="toc_span_items"><a href="#description">Description &darr;</a></span>
        <span class="toc_span_items"><a href="#parameters">Parameters &darr;</a></span>
        <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class="component">
      Indexed Mux Int is a function block that multiplexes multiple integer inputs based on a specified index.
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
        <td>in1</td>
        <td>I</td>
        <td>0</td>
        <td>-2147483647</td>
        <td>2147483647</td>
        <td></td>
      </tr>
      <tr>
        <td>in2</td>
        <td>I</td>
        <td>0</td>
        <td>-2147483647</td>
        <td>2147483647</td>
        <td></td>
      </tr>
      <tr>
        <td>in3</td>
        <td>I</td>
        <td>0</td>
        <td>-2147483647</td>
        <td>2147483647</td>
        <td></td>
      </tr>
      <tr>
        <td>in4</td>
        <td>I</td>
        <td>0</td>
        <td>-2147483647</td>
        <td>2147483647</td>
        <td></td>
      </tr>
      <tr>
        <td>in5</td>
        <td>I</td>
        <td>0</td>
        <td>-2147483647</td>
        <td>2147483647</td>
        <td></td>
      </tr>
      <tr>
        <td>in6</td>
        <td>I</td>
        <td>0</td>
        <td>-2147483647</td>
        <td>2147483647</td>
        <td></td>
      </tr>
      <tr>
        <td>in7</td>
        <td>I</td>
        <td>0</td>
        <td>-2147483647</td>
        <td>2147483647</td>
        <td></td>
      </tr>
      <tr>
        <td>in8</td>
        <td>I</td>
        <td>0</td>
        <td>-2147483647</td>
        <td>2147483647</td>
        <td></td>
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
        <td class="portsEvent">event_in</td>
        <td>StartPort</td>
        <td>Input event to start the multiplexing process.</td>
      </tr>
      <tr>
        <td class="portsData">index</td>
        <td>InputPort</td>
        <td>Specifies the index for selecting the input to be passed through.</td>
      </tr>
      <tr>
        <td class="portsData">in1</td>
        <td>InputPort</td>
        <td>Integer input value 1 to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsData">in2</td>
        <td>InputPort</td>
        <td>Integer input value 2 to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsData">in3</td>
        <td>InputPort</td>
        <td>Integer input value 3 to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsData">in4</td>
        <td>InputPort</td>
        <td>Integer input value 4 to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsData">in5</td>
        <td>InputPort</td>
        <td>Integer input value 5 to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsData">in6</td>
        <td>InputPort</td>
        <td>Integer input value 6 to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsData">in7</td>
        <td>InputPort</td>
        <td>Integer input value 7 to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsData">in8</td>
        <td>InputPort</td>
        <td>Integer input value 8 to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsData">output</td>
        <td>OutputPort</td>
        <td>The result of the multiplexing based on the selected input.</td>
      </tr>
      <tr>
        <td class="portsEvent">event_out</td>
        <td>FinishPort</td>
        <td>Output event indicating the completion of the multiplexing process.</td>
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