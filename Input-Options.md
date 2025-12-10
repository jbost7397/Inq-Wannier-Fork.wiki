Place to save input options (especially the ones we added) for easy reference: 

<p align="center"><b>Ground State:</b></p>

<table>
<tbody>
<tr>
<th>Option</th>
<th>Description</th></tr>

</td></tr>
<tr>
<td> .no_hf_update() </td>
<td colspan="1">&nbsp;
When computing the ground state, converge the GGA portion of a hybrid functional prior to including exact exchange in the calculation. Default is to include exact exchange at all SCF steps. Only relevant for inputs using hybrid functionals

<pre>Example:
inq::options::ground_state{}.energy_tolerance(1e-8_Ha).no_hf_update(); </pre>

</td></tr>

<tr>
<td> .steepest_descent() </td>
<td colspan="1">&nbsp;
Use steepest descent as the Eigensolver. Currently the default and only option.

<pre>Example:
options::ground_state{}.calculate_forces().mixing(0.05).steepest_descent(); </pre>

</td></tr>

<tr>
<td> .mixing(double mixing_factor) </td>
<td colspan="1">&nbsp;
Mixing factor for SCF. Determines how much weight is given to the newly computed density vs the previous density. Default value is 0.3.

<pre>Example:
options::ground_state{}.calculate_forces().mixing(0.05); </pre>

</td></tr>

<tr>
<td> .energy_tolerance(double etol) </td>
<td colspan="1">&nbsp;
Sets energy tolerance for SCF calculations. Default value is 1e-6 atomic units. Default units are atomic units.

<pre>Example:
inq::options::ground_state{}.energy_tolerance(1e-8_Ha); </pre>

</td></tr>

<tr>
<td> .linear_mixing() 
.broyden mixing() </td>
<td colspan="1">&nbsp;
Mixing algorithm options for SCF calculations. Default is Broyden mixing. 

<pre>Example:
inq::options::ground_state{}.mixing(0.05).steepest_descent().linear_mixing(); </pre>

</td></tr>

<tr>
<td> .max_steps(double steps) </td>
<td colspan="1">&nbsp;
Sets the maximum number of steps for the SCF calculation. The calculation will complete upon reaching the set energy tolerance or the max steps. Default is 200 

<pre>Example:
inq::options::ground_state{}.steepest_descent().energy_tolerance(1.e-8_Ha).max_steps(1000); </pre>

</td></tr>

<tr>
<td> .calc_forces() </td>
<td colspan="1">&nbsp;
Tells the SCF solver to calculate and print the forces once the SCF calculation is complete. Default is false, and this option can be added to the ground state chain to calculate and print the forces. 

<pre>Example:
options::ground_state{}.calculate_forces().mixing(0.05); </pre>

</td></tr>

<tr>
<td> .silent() </td>
<td colspan="1">&nbsp;
Turns off printing of any SCF output. SCF will run but nothing is printed. Default is false, with full printing. Be careful with this option, only use if very sure of what you are doing. 

<pre>Example:
inq::options::ground_state{}.energy_tolerance(1e-6_Ha).silent(); </pre>

</td></tr>

<tr>
<td> save(parallel::communicator & comm, std::string const & dirname) </td>
<td colspan="1">&nbsp;
Save the specified ground state options. When running SCF calculations you create an SCF solver. This saves the solver's input. Save takes two arguments, first the parallel communicator (default is comm) and second the path to the directory you are saving too.

<pre>Example:
parallel::communicator comm{boost::mpi3::environment::get_world_instance()};
auto solver = options::ground_state{}.calculate_forces().mixing(0.05).steepest_descent().linear_mixing(); 
solver.save(comm, "save_options_ground_state"); </pre>

</td></tr>

<tr>
<td> load(std::string const & dirname) </td>
<td colspan="1">&nbsp;
Load previously saved ground state options. Load takes one argument the path to the directory the options for the SCF solver should be loaded from. 

<pre>Example:
auto read_solver = options::ground_state::load("save_options_ground_state"); </pre>

</td></tr>

</tbody></table>

<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>

<p align="center"><b>Real-Time:</b></p>

<table>
<tbody>
<tr>
<th>Option</th>
<th>Description</th></tr>

</td></tr>
<tr>
<td> .dt(double time) </td>
<td colspan="1">&nbsp;
Time step for real-time TDDFT calculations. Default time step is 0.01 atomic units. Default units are atomic units. 

<pre>Example:
inq::options::real_time{}.num_steps(1000).dt(0.05_a) </pre>

</td></tr>

<tr>
<td> .num_steps(double real_time_steps) </td>
<td colspan="1">&nbsp;
Specifies the number of real-time TDDFT steps to be run. Default value is 100. 

<pre>Example:
inq::options::real_time{}.num_steps(1000).dt(0.05_a) </pre>

</td></tr>

<tr>
<td> .propagation_time(double value) </td>
<td colspan="1">&nbsp;
Sets the number of step so that the total propagation time is (slightly larger than) `value`. Note that this variable directly calculates the number of steps based on the currently defined time-step. Default units are atomic units. Be sure units of `value` match that of the time step

<pre>Example:
inq::options::real_time{}.propagation_time(100.0_a) </pre>

</td></tr>



