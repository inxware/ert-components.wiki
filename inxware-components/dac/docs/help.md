<!DOCTYPE html>
<html lang="en">

<head>
    <meta http-equiv="content-type" content="text/html; charset=windows-1252">
    <!--place style sheet in the same directory as the help.html for each component, or in any directory up to 3 levels above help.html-->
    <link rel="StyleSheet" href="iabStyle.css" type="text/css">
    <link rel="StyleSheet" href="../iabStyle.css" type="text/css">
    <link rel="StyleSheet" href="../../iabStyle.css" type="text/css">
    <link rel="StyleSheet" href="../../../iabStyle.css" type="text/css">
</head>

<body>
    <div class="page_container">
        <div id="toc_container">
            <span class="toc_span">Digital-to-Analog Converter</span>
             <p class="component">
             The DAC component provides functionality for Digital-to-Analog Conversion, allowing users to set output values on specified channels. This component can be configured with various parameters, such as maximum output values and sampling rates, to accommodate different conversion needs.
             </p>

        <!--Parameters-->
        <div class="section_heading">
            <span id="parameters" class="toc_span">Parameters</span>
            <div class="toc_span_items"><a href="#ports">Ports &#8595;</a></div>
        </div>
        <table class="table_params">
            <tbody>
                <tr>
                    <th style="width:60px;">name</th>
                    <th>type</th>
                    <th>default</th>
                    <th>min.</th>
                    <th>max.</th>
                    <th>description</th>
                </tr>
                <tr>
                    <td>channel</td>
                    <td>Integer</td>
                    <td>0</td>
                    <td>0</td>
                    <td>100</td>
                    <td>The channel of the DAC</td>
                </tr>
                <tr>
                    <td>max</td>
                    <td>Integer</td>
                    <td>10000</td>
                    <td>1</td>
                    <td>2147483647</td>
                    <td>The maximum value of the value input port</td>
                </tr>
                <tr>
                    <td>sample rate</td>
                    <td>Integer</td>
                    <td>1000000</td>
                    <td>1</td>
                    <td>2147483647</td>
                    <td>The sampling rate for modulation modes with low-pass filters</td>
                </tr>
            </tbody>
        </table>

        <!--Ports - form - short desc: long desc-->
        <div class="section_heading">
            <span id="ports" class="toc_span">Ports</span>
            <span class="toc_span_items"><a href="#parameters">Params &#8593; </a></span>
        </div>
        <table class="table">
            <tbody>
                <tr>
                    <th>In Ev.</th>
                    <th>Description</th>
                </tr>
                <tr>
                    <td class="ports"><a name="[In]set">set</a></td>
                    <td>Initiates setting the DAC output value.</td>
                </tr>
                <tr>
                    <th>Data In</th>
                    <th>Description</th>
                </tr>
                <tr>
                    <td class="ports"><a name="[In]value">value</a></td>
                    <td>Input value for the DAC channel.</td>
                </tr>
                <tr>
                    <th>Out Ev.</th>
                    <th>Description</th>
                </tr>
                <tr>
                    <td class="ports"><a name="[Out]done">--</a></td>
                    <td>Indicates the completion of a set operation.</td>
                </tr>
            </tbody>
        </table>
    </div>
</body>

</html>