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
      <span class="toc_span">cgi2json Function Block</span>
      <!--these display in reverse order because they use float:right-->
      <span class="toc_span_items"><a href="#misc">Misc	&darr;</a></span>
      <span class="toc_span_items"><a href="#parameters">Params &darr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &darr;</a></span>
    </div>

    <!--General Description-->
    <p class=component>
      The `cgi2json` function block is designed to convert a CGI (Common Gateway Interface) string into its JSON representation. 
      This is useful for web applications that need to process CGI query strings and convert them into a more usable JSON format.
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
        <th  style="width:60px;">Name</th>
        <th>Type</th>
        <th>Default</th>
        <th>Min.</th>
        <th>Max.</th>
        <th>Description</th>
      </tr>
      <tr>
        <td>n/a</td>
        <td>n/a</td>
        <td>n/a</td>
        <td>n/a</td>
        <td>n/a</td>
        <td>This block does not have configurable parameters.</td>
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
        <td class="portsEvent"><a name="[In]convert">convert</a></td>
        <td>Event to trigger the conversion process from CGI to JSON string.</td>
      </tr>
      <tr>
        <th >Data In</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsStr"><a name="[In]cgi">cgi</a></td>
        <td>CGI input string that is to be converted into JSON format.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[In]cgi_len">cgi_len</a></td>
        <td>Length of the CGI input string.</td>
      </tr>
      <tr>
        <th >Data Out</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsStr"><a name="[Out]json">json</a></td>
        <td>JSON formatted string output after conversion from the CGI input string.</td>
      </tr>
      <tr>
        <td class="portsInt"><a name="[Out]json_len">json_len</a></td>
        <td>Length of the JSON output string.</td>
      </tr>
      <tr>
        <th >Out Ev.</th><th>Description</th>
      </tr>
      <tr>
        <td class="portsEvent"><a name="[Out]done">done</a></td>
        <td>Event triggered after the conversion process is completed.</td>
      </tr>
    </table>


    <div class="section_heading">
      <span id="misc" class="toc_span">Misc</span>
      <span class="toc_span_items"><a href="#toc_container">Top &uarr;</a></span>
      <span class="toc_span_items"><a href="#ports">Ports &uarr;</a></span>
      <span class="toc_span_items"><a href="#parameters">Params &uarr; </a></span>
    </div>
     <table>
      <tr class="fsm_row">
        <td style="width:90px;">
          <b>State Machine</b>
        </td>
        <td colspan=5>
          <span class="fsm_blob">state0<sub>0</sub></span> [doa,dob]&rarr;
          <span class="fsm_blob">state1</span> [doc]&rarr;&larr;[dod,doe]
          <span class="fsm_blob">state2</span>
          &otimes;&nbsp;
          <span class="fsm_blob">state1</span> [dof]&rarr;[dog,dog]
          <span class="fsm_blob">state3</span> [doh]&rarr;
          <span class="fsm_blob">state5</span>
        </td>
      </tr>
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
