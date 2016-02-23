Welcome to the **roboptim-core-plugin-ipopt** Wiki.

## Tuning guide for Ipopt parameters

Like most NLP solvers, Ipopt is highly customizable. Even though its parameters and options are all described in the [official documentation](http://www.coin-or.org/Ipopt/documentation/node39.html), it can be quite difficult to know which parameters really matter when one is trying to optimize the resolution of an optimization problem. The official Ipopt documentation provides a quick "[Hints And Tricks](https://projects.coin-or.org/Ipopt/wiki/HintsAndTricks)" page that explains some key considerations, but this may not always be enough to achieve desired performances.

Note that all the options described here should be prefixed by `ipopt.` in RobOptim, for instance:

```cpp
solver.parameters ()["ipopt.tol"].value = 1e-3;
solver.parameters ()["ipopt.linear_solver"].value = std::string ("ma57");
solver.parameters ()["ipopt.mu_strategy"].value = std::string ("adaptive");
```

Note that `string` parameters should be explicitly initialized as `std::string` (else `const char*` will be converted to `bool`).

### [Termination](http://www.coin-or.org/Ipopt/documentation/node41.html)

TODO

### [NLP](http://www.coin-or.org/Ipopt/documentation/node43.html)

Be warned that [`bound_relax_factor`](http://www.coin-or.org/Ipopt/documentation/node43.html#SECTION000114010000000000000) changes the bounds of the problems, and only the final solution is projected back on the user bounds if [`honor_original_bounds `](http://www.coin-or.org/Ipopt/documentation/node43.html#SECTION000114020000000000000) is set to `yes` (default behavior). This implies that intermediate values operate on the relaxed problem, which may not be what you want if you rely on them in your callbacks.

### [NLP Scaling](http://www.coin-or.org/Ipopt/documentation/node42.html)

[`nlp_scaling_max_gradient`](http://www.coin-or.org/Ipopt/documentation/node42.html#SECTION000113030000000000000): _if the maximum gradient is above this value, then gradient based scaling will be performed_. This option is only used if `nlp_scaling_method` is set to `gradient-based`. In some cases (e.g. when the maximum gradient is lower than the default value), convergence can be greatly improved by lowering this value that defaults to `100`. In some robotics-related problems, we ended up using `0.1` to force the use of gradient-based scaling, thus increasing our convergence rate. All of this depends on the scaling of your problem.

### [Initialization](http://www.coin-or.org/Ipopt/documentation/node44.html)

Note that Ipopt [may not start at the starting point provided](https://projects.coin-or.org/Ipopt/ticket/203) if it is too close to the bounds. This can be controlled with the ​[bound_frac](http://www.coin-or.org/Ipopt/documentation/node44.html#SECTION000115010000000000000) and [bound_push](http://www.coin-or.org/Ipopt/documentation/node44.html#SECTION000115020000000000000) options.

### [Restoration Phase](http://www.coin-or.org/Ipopt/documentation/node49.html)

[`start_with_resto`](http://www.coin-or.org/Ipopt/documentation/node49.html#SECTION0001110040000000000000): this option may be worth activating if the initial point is highly infeasible.

### [Linear Solver](http://www.coin-or.org/Ipopt/documentation/node50.html)

Ipopt relies on linear solvers for the computation of search directions. On small/simple problems, this should not have much of an impact, but larger problems can really benefit from efficient linear solvers. Here is a list of such solvers that can be used by setting the [`linear_solver`](http://www.coin-or.org/Ipopt/documentation/node50.html#SECTION0001111010000000000000) parameter:

* [`MUMPS`](http://mumps.enseeiht.fr/): public domain solver. There should be a package for your Linux distribution, else it is bundled with Ipopt.
* [`MA27`, `MA57`](http://www.hsl.rl.ac.uk/ipopt/): HSL solvers. Use the Academic Licence if you can for more recent versions. Prefer `MA57` to `MA27`.

### Debugging

Ipopt also offers several debugging options that should be disabled in release mode:

* [`check_derivatives_for_naninf`](http://www.coin-or.org/Ipopt/documentation/node43.html#SECTION000114030000000000000): check the Jacobian and Hessian matrices for `NaN`/`Inf`.

* [`derivative_test`](http://www.coin-or.org/Ipopt/documentation/node53.html#SECTION0001114010000000000000): enable Ipopt's derivative checker. This is only done once before the optimization. For more extensive derivative testing, use RobOptim's finite-differences check instead.

* [`print_level`](http://www.coin-or.org/Ipopt/documentation/node40.html#SECTION000111010000000000000): use Ipopt's logging feature. [`output_file`](http://www.coin-or.org/Ipopt/documentation/node40.html#SECTION000111060000000000000) should be set to save the logs to a file. The maximum value for this option is `12`, but `5` or `7` should be more than enough for most debugging tasks.

* [`print_user_options`](http://www.coin-or.org/Ipopt/documentation/node40.html#SECTION000111020000000000000): print all options set by the user. This can be useful if you think that the options you're setting are not properly forwarded to Ipopt.

## Callback

RobOptim's callback functions can also be used to:
* analyze data forwarded by Ipopt in the [`intermediate_callback`](http://www.coin-or.org/Ipopt/documentation/node23.html#SECTION00053410000000000000) function (e.g. `"ipopt.mode"`: regular or restoration),
* decide whether to stop the optimization process based on a user-defined stop criterion. One simply needs to set `"ipopt.stop"` to `true` and the optimization will end.

## Related papers

For a better understanding of Ipopt and its algorithms, you can refer to its [related papers](https://projects.coin-or.org/Ipopt/wiki/IpoptPapers).

## API documentation

- [Documentation (HEAD)](http://www.roboptim.net/roboptim-core-plugin-ipopt/doxygen/HEAD/)
- [Documentation (v3.2)](http://www.roboptim.net/roboptim-core-plugin-ipopt/doxygen/v3.2)
- [Documentation (v2.0)](http://www.roboptim.net/roboptim-core-plugin-ipopt/doxygen/v2.0)