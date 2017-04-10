# Using the software

For now, refer to the model definition and result HTML files included with the documentation and test resources of Especia. 

A summary is listed in the table below, where {_name_} denotes a mandatory parameter, {_names_} denotes a space-separated list of mandatory parameters, [_name_] refers to an optional parameter, and [...] denotes an optional component of a command.

<table>
<tr align="left" valign="top">
<th width="65%">Program name and usage</th>
<th>Purpose</th>
</tr>
<tr align="left" valign="top">
<td><strong>especia</strong> {<em>parameters</em>} <strong>&lt;</strong> {<em>model file</em>} [<strong>&gt;</strong> {<em>result file</em>}]</td>
<td>Many-multiplet inversion</td>
</tr>
<tr align="left" valign="top">
<td><strong>especid</strong> {<em>parameters</em>} <strong>&lt;</strong> {<em>model file</em>} [<strong>&gt;</strong> {<em>result file</em>}]</td>
<td>Doppler profile inversion</td>
</tr>
<tr align="left" valign="top">
<td><strong>especiv</strong> {<em>parameters</em>} <strong>&lt;</strong> {<em>model file</em>} [<strong>&gt;</strong> {<em>result file</em>}]</td>
<td>Voigt profile inversion (pseudo-Voigt approximation)</td>
</tr>
<tr align="left" valign="top">
<td><strong>especix</strong> {<em>parameters</em>} <strong>&lt;</strong> {<em>model file</em>} [<strong>&gt;</strong> {<em>result file</em>}]</td>
<td>Voigt profile inversion (extended pseudo-Voigt approximation)</td>
</tr>
<tr align="left" valign="top">
<td><strong>ecom</strong> <strong>&lt;</strong> {<em>result file</em>} [<strong>&gt;</strong> {<em>target file</em>}]</td>
<td>Extract command</td>
</tr>
<tr align="left" valign="top">
<td><strong>edat</strong> <strong>&lt;</strong> {<em>result file</em>} [<strong>&gt;</strong> {<em>target file</em>}]</td>
<td>Extract spectrum data</td>
</tr>
<tr align="left" valign="top">
<td><strong>elog</strong> <strong>&lt;</strong> {<em>result file</em>} [<strong>&gt;</strong> {<em>target file</em>}]</td>
<td>Extract log data</td>
</tr>
<tr align="left" valign="top">
<td><strong>emes</strong> <strong>&lt;</strong> {<em>result file</em>} [<strong>&gt;</strong> {<em>target file</em>}]</td>
<td>Extract status messages</td>
</tr>
<tr align="left" valign="top">
<td><strong>emod</strong> <strong>&lt;</strong> {<em>result file</em>} [<strong>&gt;</strong> {<em>target file</em>}]</td>
<td>Extract model definition</td>
</tr>
<tr align="left" valign="top">
<td><strong>erun</strong> {<em>result file</em>} {<em>target file</em>} [<em>cost function values</em>]</td>
<td>Re-run a result file</td>
</tr>
<tr align="left" valign="top">
<td><strong>etee</strong> {<em>flux file</em>} {<em>uncertainty file</em>} [<em>skip</em>] [<strong>&gt;</strong> {<em>target file</em>}]</td>
<td>Merge separate flux and uncertainty data</td>
</tr>
</table>