# Using the software

## Summary of commands

A summary of commands is listed in the tables below, where _{argument}_ denotes a mandatory argument, _{arguments}_ denotes a list of mandatory arguments, _[argument]_ denotes an optional argument, _[arguments]_ denotes a list of optional arguments, and _[...]_ denotes an optional part of the command line.

##### Table 1: Commands

<table>
<tr align="left" valign="top">
<th width="60%">Program name and usage</th>
<th>Purpose</th>
</tr>
<tr align="left" valign="top">
<td><strong>azafran</strong> {parameters} &lt; {model file} [&gt; {result file}]</td>
<td>Perform a many-multiplet inversion</td>
</tr>
<tr align="left" valign="top">
<td><strong>curcuma</strong> {parameters} &lt; {model file} [&gt; {result file}]</td>
<td>Perform a Doppler profile inversion</td>
</tr>
<tr align="left" valign="top">
<td><strong>oregano</strong> {parameters} &lt; {model file} [&gt; {result file}]</td>
<td>Perform a Voigt profile inversion (pseudo-Voigt approximation)</td>
</tr>
<tr align="left" valign="top">
<td><strong>pimiento</strong> {parameters} &lt; {model file} [&gt; {result file}]</td>
<td>Perform a Voigt profile inversion (extended pseudo-Voigt approximation)</td>
</tr>
<tr align="left" valign="top">
<td><strong>ecom</strong> &lt; {result file} [&gt; {target file}]</td>
<td>Extract the command included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>edat</strong> &lt; {result file} [&gt; {target file}]</td>
<td>Extract the section data included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>elog</strong> &lt; {result file} [&gt; {target file}]</td>
<td>Extract the log data included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>emes</strong> &lt; {result file} [&gt; {target file}]</td>
<td>Extract the status messages included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>emod</strong> &lt; {result file} [&gt; {target file}]</td>
<td>Extract the model definition included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>erun</strong> {result file} {target file} [values]</td>
<td>Run the command included with a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>ezip</strong> {flux file} {uncertainty file} [lines to skip] [&gt; {target file}]</td>
<td>Merge separate flux and uncertainty data files</td>
</tr>
</table>

##### Table 2: Argument lists

<table>
<tr align="left" valign="top">
<th width="25%">Argument list</th>
<th>Arguments</th>
</tr>
<tr>
<tr align="left" valign="top">
<td>{parameters}</td>
<td>{random seed} {parent number} {population size} {initial step size} {accuracy goal} {stop generation} {trace modulus}</td>
</tr>
<tr>
<td>[values]</td>
<td>[value of cost function] [value of cost function] ... </td>
</tr>
</table>

*Note that the population size must be twice the parent number or greater. No error message is given, if it is not, however.*

##### Table 3: Arguments

<table>
<tr align="left" valign="top">
<th width="25%">Argument</th>
<th width="25%">Type</th>
<th>Description</th>
</tr>
<tr align="left" valign="top">
<td>{random seed}</td>
<td>Positive integer (up to 64 bits)</td>
<td>The seed of the random number generator</td>
</tr>
<tr align="left" valign="top">
<td>{parent number}</td>
<td>Positive integer</td>
<td>The number of parents of the evolution strategy</td>
</tr>
<tr align="left" valign="top">
<td>{population size}</td>
<td>Positive integer</td>
<td>The population size of the evolution strategy (must be twice the parent number or greater)</td>
</tr>
<tr align="left" valign="top">
<td>{initial step size}</td>
<td>Positive real</td>
<td>The initial global step size of the evolution strategy</td>
</tr>
<tr align="left" valign="top">
<td>{accuracy goal}</td>
<td>Positive real</td>
<td>The accuracy goal of the evolution strategy</td>
</tr>
<tr align="left" valign="top">
<td>{stop generation}</td>
<td>Positive integer</td>
<td>The stop generation of the evolution strategy</td>
</tr>
<tr align="left" valign="top">
<td>{trace modulus}</td>
<td>Positive integer</td>
<td>The trace modulus <em>m</em> (every <em>m</em>th generation is logged)</td>
</tr>
<tr align="left" valign="top">
<td>{model file}</td>
<td>Pathname</td>
<td>The pathname of the model definition file</td>
</tr>
<tr align="left" valign="top">
<td>{result file}</td>
<td>Pathname</td>
<td>The pathname of the HTML result file</td>
</tr>
<tr align="left" valign="top">
<td>{target file}</td>
<td>Pathname</td>
<td>The pathname of the target file</td>
</tr>
<tr align="left" valign="top">
<td>[value of cost function]</td>
<td>Positive real</td>
<td>The expected value of the cost function for a section of spectroscopic data. Used for testing only</td>
</tr>
<tr align="left" valign="top">
<td>{flux file}</td>
<td>Pathname</td>
<td>The pathname of the flux data file</td>
</tr>
<tr align="left" valign="top">
<td>{uncertainty file}</td>
<td>Pathname</td>
<td>The pathname of the uncertainty data file</td>
</tr>
<tr align="left" valign="top">
<td>[lines to skip]</td>
<td>Positive integer</td>
<td>The number of lines to skip at the beginning of a source file</td>
</tr>
</table>

For further detail, refer to the source code and the example model definition and result HTML files included with Especia.

## Concatenation of commands

Commands sending `>` output to and receiving `<` input from standard streams may be concatenated `|` on the command line. For example

    emod < {result file} | $(ecom < {result file}) | tee {target file} | elog

extracts the model definition (`emod`) and command (`ecom`) from a result HTML file, sends the model definition to the extracted command, which sends its output to the `tee` command, which echoes its input into a target file and to the standard output stream, which is filtered (`elog`) to display log messages of the extracted command.
