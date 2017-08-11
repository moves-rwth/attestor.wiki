Attestor is called from the command line by typing

```{r, engine='sh'}
attestor -sf YOUR_SETTINGSFILE
```
where `YOUR_SETTINGSFILE` is a [[json-formatted settings file |settings-file ]].

### Optional Command Line Options 

Additionally basic properties may be controlled via the command line, while more advanced settings may be conducted in the settings file only. 

Careful: options specified via the command-line *overwrite* those specified in the settings file!

The following command-line options are available.
 * general
   * ```-rp PATH``` Sets the path prefix, that is prepended to *every* specified path (for input as well as output settings).

 * state space generation  
   * ```-m METHOD_NAME``` Sets the method, that is to be analysed.
   * ```-d INT_VALUE``` Specifies the size of the neighbourhood of each variable, which is not considered for abstraction. A value of 1 e.g. means, that the subgraph reachable in 1 step from a variable, is not abstracted.
   * ```-msp INT_VALUE``` The analysis aborts with an error message after the number of states in the state space exceeds the specified value.
   * ```-mh INT_VALUE``` The analysis aborts with an error message after one state exceeds the specified value.
   * ```-ar``` If this option is enabled, abstraction ignores the depth argument specified with ```-d``` at return statements. Note: This may reduce the number of terminal states of a method and thereby shrink the overall state space considerately!
   * ```-at INT_VALUE``` This number specifies from which heap configuration size on, the abstraction distance is set to 0. Note: This affects only those heap configurations, whose size exceed this threshold! TODO: This option is only applicable, if indexed mode is enabled! (still true?)

* model checking
   * ```-mc FORMULAE_STRING``` This option enables model checking for the provided [[LTL formulae| ]]. The latter are given by a comma-separated string. 
* output 
   * ```-v``` Enables debug output.
   * ```-html``` Exports the generated state space.
   * ```-ghtml``` Exports the utilised grammar. TODO: not yet implemented!