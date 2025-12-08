Place to save input options (especially the ones we added) for easy reference: 

Ground State: 

</td></tr>
<tr>
<td> .no_hf_update() </td>
<td colspan="1">&nbsp;
When computing the ground state, converge the GGA portion of a hybrid functional prior to including exact exchange in the calculation. Default is to include exact exchange at all SCF steps. Only relevant for inputs using hybrid functionals

<pre>Example:
inq::options::ground_state{}.energy_tolerance(1e-8_Ha).no_hf_update()); </pre>

</td></tr>

<tr>
<td>species</td>
<td>The species command associates a species name with a given pseudopotential file.&nbsp;

<pre>Syntax:
species [species name] [xml filename] </pre>

<pre>Example:
species hydrogen hydrogen.xml </pre>

</td></tr>

