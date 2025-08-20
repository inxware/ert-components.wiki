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
      <span class="toc_span">Numeric Multiplexer Function Block</span>
      <!--these display in reverse order because they use float:right-->
      <span class="toc_span_items"><a href="#misc">Misc &darr;</a></span>
      <span class="toc_span_items"><a href="#parameters">Params &darr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class=component>
      The `Numeric Multiplexer` function block allows the selection of one of several numeric input signals. It enables the management and routing of multiple input signals to a single output based on the provided selection criteria.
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
      <tr>
        <th>Data In</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsBool"><a name="[In]negative">negative</a></td>
        <td>Flag indicating whether the selected signal should be negated.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[In]n1">n1</a></td>
        <td>First input numeric signal to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[In]n2">n2</a></td>
        <td>Second input numeric signal to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[In]n3">n3</a></td>
        <td>Third input numeric signal to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[In]n4">n4</a></td>
        <td>Fourth input numeric signal to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[In]n5">n5</a></td>
        <td>Fifth input numeric signal to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[In]n6">n6</a></td>
        <td>Sixth input numeric signal to be multiplexed.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[In]d1">d1</a></td>
        <td>First selection criterion for input signals.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[In]d2">d2</a></td>
        <td>Second selection criterion for input signals.</td>
      </tr>
      <tr>
        <th>Data Out</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsReal"><a name="[Out]o">o</a></td>
        <td>Primary output signal after selection and processing based on the selection index.</td>
      </tr>
      <tr>
        <td class="portsReal"><a name="[Out]o">o1</a></td>
        <td>Secondary output signal after selection and processing based on the selection index.</td>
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
