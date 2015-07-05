* Remove templating on Dimension and ControlDimension; make these dynamic
* Generalize L2ProjectOnLagrangeBases1 and use it in all test code.
* Combine TimeIteration and ToleranceIteration into a single object.
* Allow for control domains which are a function of time and space
* It currently matters what order each linear system is associated with an iteration; this is bad
	* Possible solution 1: Each Iteration has to specify a list of members
	* Possible solution 2: Each IterationNode has to associate with an Iteration on creation
	* Possible solution 3: Infer the order from the associations between iteration nodes (automatic)
* Step into feature for iterations
* Migrate to CMake
* Parallelize
	* General producer/consumer queue
	* Parallelize policy iteration by splitting domain
* Remove branching in BlackScholes.hpp