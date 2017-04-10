# Using the software

A summary of commands is listed in the tables below, where _{name}_ denotes a mandatory argument, _{names}_ denotes a list of mandatory arguments, _[name]_ denotes an optional argument, and _[...]_ denotes an optional component of a command.

<table>
<tr align="left" valign="top">
<th width="60%">Program name and usage</th>
<th>Purpose</th>
</tr>
<tr align="left" valign="top">
<td><strong>especia</strong> {<em>parameters</em>} &lt; {<em>model file</em>} [&gt; {<em>result file</em>}]</td>
<td>Perform a many-multiplet inversion</td>
</tr>
<tr align="left" valign="top">
<td><strong>especid</strong> {<em>parameters</em>} &lt; {<em>model file</em>} [&gt; {<em>result file</em>}]</td>
<td>Perform a Doppler profile inversion</td>
</tr>
<tr align="left" valign="top">
<td><strong>especiv</strong> {<em>parameters</em>} &lt; {<em>model file</em>} [&gt; {<em>result file</em>}]</td>
<td>Perform a Voigt profile inversion (pseudo-Voigt approximation)</td>
</tr>
<tr align="left" valign="top">
<td><strong>especix</strong> {<em>parameters</em>} &lt; {<em>model file</em>} [&gt; {<em>result file</em>}]</td>
<td>Perform a Voigt profile inversion (extended pseudo-Voigt approximation)</td>
</tr>
<tr align="left" valign="top">
<td><strong>ecom</strong> &lt; {<em>result file</em>} [&gt; {<em>target file</em>}]</td>
<td>Extract the command included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>edat</strong> &lt; {<em>result file</em>} [&gt; {<em>target file</em>}]</td>
<td>Extract the section data included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>elog</strong> &lt; {<em>result file</em>} [&gt; {<em>target file</em>}]</td>
<td>Extract the log data included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>emes</strong> &lt; {<em>result file</em>} [&gt; {<em>target file</em>}]</td>
<td>Extract the status messages included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>emod</strong> &lt; {<em>result file</em>} [&gt; {<em>target file</em>}]</td>
<td>Extract the model definition included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>erun</strong> {<em>result file</em>} {<em>target file</em>} [<em>values</em>]</td>
<td>Run the command included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>etee</strong> {<em>flux data file</em>} {<em>uncertainty data file</em>} [<em>lines to skip</em>] [&gt; {<em>target file</em>}]</td>
<td>Merge separate flux and uncertainty data files</td>
</tr>
</table>
   
<table>
<tr align="left" valign="top">
<th width="25%">List</th>
<th>Arguments</th>
</tr>
<tr>
<tr align="left" valign="top">
<td>{<em>parameters</em>}</td>
<td>{<em>random seed</em>} {<em>parent number</em>} {<em>population size</em>} {<em>initial global step size</em>} {<em>accuracy goal</em>} {<em>stop generation</em>} {<em>trace modulus</em>}</td>
</tr>
<tr>
<td>[<em>values</em>]</td>
<td>[<em>value of cost function</em>] [<em>value of cost function</em>] ... </td>
</tr>
</table>

<table>
<tr align="left" valign="top">
<th width="25%">Argument</th>
<th width="25%">Type</th>
<th>Description</th>
</tr>
<tr align="left" valign="top">
<td>{<em>random seed</em>}</td>
<td>Positive integer</td>
<td>The seed of the random number generator</td>
</tr>
</tr>
<tr align="left" valign="top">
<td>{<em>parent number</em>}</td>
<td>Positive integer</td>
<td>The number of parents of the evolution strategy</td>
</tr>
</tr>
<tr align="left" valign="top">
<td>{<em>population size</em>}</td>
<td>Positive integer</td>
<td>The population size of the evolution strategy (must be twice the parent number or greater)</td>
</tr>
</tr>
<tr align="left" valign="top">
<td>{<em>initial global step size</em>}</td>
<td>Positive real</td>
<td>The initial global step size of the evolution strategy</td>
</tr>
<tr align="left" valign="top">
<td>{<em>accuracy goal</em>}</td>
<td>Positive real</td>
<td>The accuracy goal of the evolution strategy</td>
</tr>
</tr>
</tr>
<tr align="left" valign="top">
<td>{<em>stop generation</em>}</td>
<td>Positive integer</td>
<td>The stop generation of the evolution strategy</td>
</tr>
</tr>
<tr align="left" valign="top">
<td>{<em>trace modulus</em>}</td>
<td>Positive integer</td>
<td>The trace modulus <em>m</em> (every <em>m</em>th generation is logged)</td>
</tr>
</tr>
<tr align="left" valign="top">
<td>{<em>model file</em>}</td>
<td>Pathname</td>
<td>The pathname of the model definition file</td>
</tr>
<tr align="left" valign="top">
<td>{<em>result file</em>}</td>
<td>Pathname</td>
<td>The pathname of the HTML result file</td>
</tr>
<tr align="left" valign="top">
<td>{<em>target file</em>}</td>
<td>Pathname</td>
<td>The pathname of the target file</td>
</tr>
<tr align="left" valign="top">
<td>[<em>value of cost function</em>]</td>
<td>Real</td>
<td>The value of the cost function for a section of spectroscopic data</td>
</tr>
<tr align="left" valign="top">
<td>{<em>flux data file</em>}</td>
<td>Pathname</td>
<td>The pathname of the flux data file</td>
</tr>
<tr align="left" valign="top">
<td>{<em>uncertainty data file</em>}</td>
<td>Pathname</td>
<td>The pathname of the uncertainty data file</td>
</tr>
<tr align="left" valign="top">
<td>[<em>lines to skip</em>]</td>
<td>Unsigned integer</td>
<td>The number of lines to skip at the beginning of a source file</td>
</tr>
</table>

Programs sending `>` output to and receiving `<` input from standard streams may be concatenated `|` on the command line. For example

    emod < ${result file} | $(ecom < ${result file}) | tee ${target file} | elog

extracts the model definition (`emod`) and command (`ecom`) from a result HTML file, sends the model definition to the extracted command, which sends its output to `tee`, which echoes its input into a target file and the standard output stream, which is filtered (`elog`) for log messages of the command to display.

For further detail, refer to the source code and the example model definition and result HTML files included with Especia.