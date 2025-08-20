<html>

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
      <span class="toc_span">8-Output Indexed Integer Demultiplexer Function Block</span>
      <!--these display in reverse order because they use float:right-->
      <span class="toc_span_items"><a href="#misc">Misc &darr;</a></span>
      <span class="toc_span_items"><a href="#parameters">Params &darr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class=component>
      The `8-Output Indexed Integer Demultiplexer` function block routes a single input indexed integer signal to one of several output channels. It is designed to manage output signal distribution, ensuring that the selected channel receives the input signal based on the provided selection criteria.
    </p>

    <!--Parameters - form - short desc: long desc-->
    <div class="section_heading">
      <span id="parameters" class="toc_span">Parameters</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#misc">Misc &darr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>
    <table class="table_params">
      <tr>
        <th style="width:60px;">Name</th>
        <th>Type</th>
        <th>Default</th>
        <th>Min.</th>
        <th>Max.</th>
        <th>Description</th>
      </tr>
      <tr>
        <td>selection</td>
        <td>Integer</td>
        <td>0</td>
        <td>0</td>
        <td>7</td>
        <td>Selection index determining which output channel receives the input signal.</td>
      </tr>
    </table>

    <!--Ports - form - short desc: long desc-->
    <div class="section_heading">
      <span id="ports" class="toc_span">Ports</span>
      <span class="toc_span_items"><a href="#toc_container">Top &uarr;</a></span>
      <span class="toc_span_items"><a href="#misc">Misc &darr;</a></span>
      <span class="toc_span_items"><a href="#parameters">Params &uarr; </a></span>
    </div>
    <table class="table">
      <tr>
        <th>In Ev.</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsEvent"><a name="[In]Run_Input">Run_Input</a></td>
        <td>Event to initiate the demultiplexing process.</td>
      </tr>
      <tr>
        <th>Data In</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsInt"><a name="[In]i">i</a></td>
        <td>Input indexed integer signal to be routed to one of the outputs.</td>
      </tr>
      <tr>
        <th>Data Out</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsInt"><a name="[Out]o1">o1</a></td>
        <td>First output channel.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[Out]o2">o2</a></td>
        <td>Second output channel.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[Out]o3">o3</a></td>
        <td>Third output channel.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[Out]o4">o4</a></td>
        <td>Fourth output channel.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[Out]o5">o5</a></td>
        <td>Fifth output channel.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[Out]o6">o6</a></td>
        <td>Sixth output channel.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[Out]o7">o7</a></td>
        <td>Seventh output channel.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[Out]o8">o8</a></td>
        <td>Eighth output channel.</td>
      </tr>
      <tr>
        <th>Out Ev.</th><th>Description</th>
      </tr>
    </table>

    <div class="section_heading">
      <span id="misc" class="toc_span">Misc</span>
      <span class="toc_span_items"><a href="#toc_container">Top &uarr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &uarr;</a></span>
      <span class="toc_span_items"><a href="#parameters">Params &uarr; </a></span>
    </div>
    <table>
      <tr>
        <td class="heading-cell">
          <b>Toolbox</b>
        </td>
        <td>
          core/io/net/netx/ui/media/dsp/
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
          <a href=http://www.inx-systems.net target=_blank>inx ltd.</a>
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
