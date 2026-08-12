This page includes the conditions each aspect can check.

# Always Active

Always evaluates to true. It is a good choice for the final aspect of your signal, usually to show the "Clear" indication.

# Combination

Evaluates all aspects in `Conditions`.

* **Conditions**: an array with any aspects to evaluate.
* **Any**: if true, only 1 condition needs to be true.

# Departure

Evaluates to true if there's rolling stock in the track before this signal that can depart.

* **Include Shunting**: if true, shunting jobs are also included as "departurable".
* **Invert**: if true, evaluates to true if the rolling stock in the track is at its destination station.

# Is Dead End

Evaluates to true if the track after the signal ends.

* **Include Self Loops**: if true, considers track that loops into itself as reaching a dead end.

# Is Logic Yard

Evaluates to true if a track after the signal is a logic yard track (input, output, storage, loading, passenger storage, passenger loading).

# Is Next Aspect

Evaluates to true if there is a signal afterwards set to a specific aspect.

* **Next Id**: the aspect ID to check.

# Is Next Aspect Any

Evaluates to true if there is a signal afterwards set to any of the aspects in `Next Ids`.

* **Next Ids**: an array of aspect IDs to check.

# Is Parent Aspect

Evaluates to true if the parent signal is set to a specific aspect. A parent signal only exists in child distant signals.

* **Parent Id**: the aspect ID to check.

# Is Self Aspect Any

Evaluates to true if the current aspect is any of the aspects in `Self Ids`.

* **Self Ids**: an array of aspect IDs to check.

# Junction Branch

Evaluates to true if the junction of the signal matches the conditions.

* **Mode**: how to check.
  * **Active On Through**: active if the junction is set to the through track.
  * **Active On Diverging**: active if the junction is not set to the through track.
  * **Active On Branch**: active if the junction is set to the branch with number #.
* **Active On Branch**: if the mode is set to `Active On Branch`, this sets the branch number.

# Junction Path

Evaluates to true if all switches until the next signal match the conditions.

* **Path Mode**: how to check.
  * **Any Through**: true if at least one switch is set to through.
  * **Any Diverging**: true if at least one switch is not set to through.
  * **All Through**: true if all switches are set to through.
  * **All Diverging**: true if no switches are set to through.

# Matching Branch

Evaluates to true if the junction of the signal is aligned to it. It is always false for signals facing the junction branches.

* **Invert**: if true, evaluates to true if the junction of the signal is not aligned.

# Matching Path

Evaluates to true if all switches until the next signal are aligned to it. Switches branching away are ignored.

* **Invert**: if true, evaluates to true if any switch is not aligned.

# Max Speed

Evaluates to true if the maximum speed after the signal is below a specified value.

* **Maximum**: the speed limit to activate the aspect.
* **Ignore Yards**: if true, yard tracks are ignored. These have a limit of 50 km/h if they're the main track through a station, or 30 km/h if they're a logic track.
* **Dynamic Passing Speed**: if true, will automatically change the aspect's passing speed limit based on the track limit.

# Required Branch

Evaluates to true if the required branch of the controller matches the current branch. It is always false if there is no required branch.

* **Invert**: if true, evaluates to true if the required branch does not match the current branch.

# Required Path

Evaluates to true if the required branch of all switches until the next signal matches the current branches. Switches without a required branch are ignored.

* **Invert**: if true, evaluates to true if any switch's required branch does not match the current branch.

# Shunting Allowed

Evaluates to true if the current signal allows shunting movements.

* **Invert**: if true, evaluates to true if the current signal does not allow shunting movements.

# Special Matching Path

Behaves the same way as the [Required Path](https://github.com/WhistleWiz/dv-signals/wiki/Aspects#required-path) set to inverted, but only if enabled in the mod options.

# Special Require Reservation

Requires a signal to be reserved, but only if enabled in the mod options.

# Track Reserved

Evaluates to true if any track after the signal is reserved by another signal.

* **By Self**: if true, evaluates to true if the signal itself has reserved the track after it.
* **Invert**: if true, inverts the check result.

# Train Detected

Evaluates to true if any track after the signal has a train on it.

* **Crossing Check Mode**: how to behave when 2 tracks cross.
  * **Ignore**: ignores tracks crossing this signal's tracks.
  * **Whole Track**: also checks the tracks crossing this signal's tracks.
  * **Intersection Only**: ignores tracks crossing this signal's tracks except at the crossing point itself.

# Turntable Connected

Evaluates to true if the turntable for this signal is connected. Only works on turntable signals.

* **Invert**: if true, evaluates to true if the turntable is disconnected.