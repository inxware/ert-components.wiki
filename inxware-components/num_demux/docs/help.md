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
      <span class="toc_span">Numeric Demultiplexer Function Block</span>
      <!--these display in reverse order because they use float:right-->
      <span class="toc_span_items"><a href="#misc">Misc &darr;</a></span>
      <span class="toc_span_items"><a href="#parameters">Params &darr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class=component>
      The `Numeric Demultiplexer` function block distributes a single numeric input signal to one of several output channels. It manages the distribution of the input signal based on a selection index, ensuring that the correct output channel receives the signal.
    </p>

    <!--Parameters - form - short desc: long desc-->
    <div class="section_heading">
      <span id="parameters" class="toc_span">Parameters</span>
      <div class="toc_span_items"><a href="#toc_container">Top &uarr;</a></div>
      <div class="toc_span_items"><a href="#misc">Misc &darr;</a></div>
      <div class="toc_span_items"><a href="#ports">Ports &darr;</a></div>
    </div>

    <!--Ports - form - short desc: long desc-->
    <div class="section_heading">
      <span id="ports" class="toc_span">Ports</span>
      <span class="toc_span_items"><a href="#toc_container">Top &uarr;</a></span>
      <span class="toc_span_items"><a href="#misc">Misc &darr;</a></span>
      <span class="toc_span_items"><a href="#parameters">Params &uarr; </a></span>
    </div>
    <table class="table">
        <th>Data In</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsReal"><a name="[In]i">i</a></td>
        <td>Primary input signal to be distributed to one of the output channels.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[In]i1">i1</a></td>
        <td>Secondary input signal that may be used for selection or control purposes.</td>
      </tr>
      <tr>
        <th>Data Out</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsBool"><a name="[Out]o">o</a></td>
        <td>Output port where the selected numeric signal is directed.</td>
      </tr>
      <tr>
        <td class="portsBool"><a name="[Out]negative">-ve</a></td>
        <td>Flag indicating whether the selected output signal should be negated.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[Out]n1">n1</a></td>
        <td>First output numeric channel.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[Out]n2">n2</a></td>
        <td>Second output numeric channel.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[Out]n3">n3</a></td>
        <td>Third output numeric channel.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[Out]n4">n4</a></td>
        <td>Fourth output numeric channel.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[Out]n5">n5</a></td>
        <td>Fifth output numeric channel.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[Out]n6">n6</a></td>
        <td>Sixth output numeric channel.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[In]d1">d1</a></td>
        <td>First selection criterion for distributing the output signal.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[In]d2">d2</a></td>
        <td>Second selection criterion for distributing the output signal.</td>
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
