# companion-module-qsys-remote-control

See [HELP.md](./companion/HELP.md) and [LICENSE](./LICENSE)

Reference available here: https://q-syshelp.qsc.com/#External_Control_APIs/QRC/QRC_Overview.htm

**V0.0.1**

- Initial module
- Includes most commands available, in a rough test state

**V1.0.0**

- Fixed login bug

**V1.0.1**

- Fixed termination bug

**V1.0.2**

- Fixed mixer_set\* actions

**V2.0.0**

- Upgrades for Companion v3 compatibility
- Added support for variables: any feedbacks currently in use can be variables, and additional can be set in module config
- EngineStatus variables added
- Threshold and boolean feedbacks are now boolean feedbacks
- Better response handling and command sending

**V2.0.1**

- Fix debug logging
- Fix configuration update to resubscribe feedbacks

**V2.1.0**

- Add Snapshot.Load and Snapshot.Save methods

**V2.2.0**

- Feat: Parse variables from `textinput` options in actions & feedbacks
- Improvement: Support sequential actions
- Improvement: Add message queue
- Fix: Declare consts in `control-fade` feedback callback
- Fix: Add `name` option to `loopPlayer_start` action def. Previously referenced in callback without option def
- Chore: Update dependencies
- Chore: Use `Node 22`
- Chore: Use `Yarn 4`
- Chore: Lint

**V3.0.0**

- Feat: Connect to & control redundant Qsys Cores, with appropriate variables, logging and status updates
- Feat: `PA.PageSubmit` action
- Feat: `StatusGet` action
- Feat: `Control.Get` action
- Feat: `ChangeGroup.Poll` action
- Feat: `Relative` action option for `Control.Set`, with `Min` and `Max` range limits
- Feat: `Ramp` action option for `Control.Set` when `Type` set to `Number`
- Feat: `Type` action option for `Control.Set` to set the data type of `Value` in the message
- Feat: `Seek` and `RefID` action options for `LoopPlayer.Start`
- Feat: `Control.Set` add `learn` callback
- Feat: `Control-state` feedback
- Feat: `Verbose Logs` config option
- Feat: `Action Recorder`
- Improvement: Send keep alive `NoOp` messages when socket is connected
- Improvement: Process responses from `ChangeGroup.Poll` messages
- Improvement: Control polling via a change group for better efficiency
- Improvement: `Control.Toggle` subscribe and unsubscribe callbacks
- Improvement: `Control.Set` subscribe (when `relative` == `true`) and unsubscribe callbacks
- Improvement: After `Control.Toggle` & `Control.Set` actions update internal controls map value, value variable & check feedbacks for response UI
- Improvement: Throttled `checkFeedbacksById` for named controls for better efficiency. Previously every feedback was rechecked when any control changed
- Improvement: Debounce variable definition updates after `addControl()` calls
- Improvement: Auto set `RefID` during `LoopPlayer.Start` API call if empty.
- Improvement: Log `LoopPlayer.Error` messages
- Fix: Send boolean values as bools rather than strings (`Mixer.SetCrossPointMute`, `Mixer.SetCrossPointSolo`, `Mixer.SetInputMute`, `Mixer.SetInputSolo`, `Mixer.SetOutputMute`, `Mixer.SetCueMute`, `Mixer.SetInputCueEnable`, `Mixer.SetInputCueAfl`, `LoopPlayer.Start`)
- Fix: `Feedback on boolean control value` when value is `true`
- Fix: `LoopPlayer.Stop` & `LoopPlayer.Cancel` Send `Outputs` as array of numbers
- Fix: `Component.Set` option `Ramp` sent as number
- Remove: `ChangeGroup.AddComponentControl` action broken, and module has no system for tracking component values
- Remove: `ChangeGroup.Remove`,`ChangeGroup.Destroy`,`ChangeGroup.Poll`,`ChangeGroup.Clear`,`ChangeGroup.addControl` actions. `ChangeGroup` API calls managed internally now.
- Deprecate: `Change text to reflect control value` feedback, use variables instead.
- Deprecate: `feedbacks_enabled` config option. Feedbacks always enabled.
- Deprecate: `bundle_feedbacks` option. Controls are always polled via a `ChangeGroup` which makes the option of disabling this irrelevant.

**V3.1.0**

- Feat: `Indicator` Advanced Feedback
- Feat: `LED` Advanced Feedback
- Feat: `Level Meter` Advanced Feedback
- Improvement: `config.password` is secret
- Chore: replace `lodash` with `es-toolkit`
- Chore: Use `AbortController` to end active queue elements
- Chore: set `process.title` during `configUpdated`

**V3.1.1**

- Improvement: Throttle and batch feedback checks
- Improvement: Throttle and batch variable updates
- Improvement: refactor and expand debug logging
- Improvement: Slow `NoOp` keep alive message interval to 5s
- Improvement: Poll with recursive `setTimeout`'s to ensure promises resolve before starting next timeout interval
- Improvement: Limit drawing library cache size
- Improvement: Let companion parse action variables
- Improvement: Clear message queue on connection error / end
- Chore: Update dependencies
- Chore: Refactor use of colours

**V3.1.2**

- Fix: rebuild `yarn.lock`

**V3.1.3**

- Fix: Update `p-queue` library to patch memory leak

**V3.1.4**

- Fix: `checkKeepAlive` recursive timeouts

**V3.1.5**

- Fix: `password` handling

**V3.1.7**

- Fix: Upgrade script for `password`

**V3.1.8**

- Fix: Crash when initialising new connection

**V3.2.0**

- Feat: Value Feedbacks: Named Control Position, Named Control String Value, Named Control Value

**V3.2.1**

- Improvement: Send `logon` message (if credentials provided) in response to logon required error message.
- Improvement: Refactor logon
- Fix: Some log entries mixed up primary / secondary core references
- Fix: Correctly specify edges in throttle function
- Chore: Update some dependencies (`p-queue`, `es-toolkit`, `prettier`)

**V3.2.2**

- Improvement: Module config informs Qsys Administrator must be used to configure access control.
- Fix: Make `jsonrpc` property a string

**V3.2.3**

- Improvement: Let companion handle variable parsing
- Improvement: Multiline `variables` config field. Requires Companion `4.2.5` or greater
- Improvement: Convert `isVisible` statements to `isVisibleExpression`
- Improvement: Refactor `checkStatus`
- Fix: `LED` feedback when `circle` shape selected
- Fix: Other minor fixes and refactoring
- Chore: Change imports to work in Companion `4.3.0` as a dev module
- Chore: Update `companion-module-tools`

**V3.2.4**

- Fix: Feedback control name registration better handled inside feedback callback now. Should resolve #75 
- Improvement: Define properties on the class rather than in constructor
- Chore: Update dependencies

**V3.2.5**

- Fix: Saftey in upgrade script handling password conversion to secret text
- Improvement: Prevent possible unlimited recieve buffer growth in case of missing null bytes

**V3.2.6**

- Fix: Controls keep updating after the connection to the core drops and comes back. The change group is now rebuilt on every new connection. #93 
- Fix: Adding a control after a reconnect no longer leaves every other control without updates.
- Fix: The change group is rebuilt whenever the core reports it doesn't recognise it, rather than logging an error on every poll. #93 
- Fix: In non-redundant mode, a dropped connection now shows as Disconnected or Connection failure. It no longer keeps showing "Core active". #93 
- Fix: A change group rebuild that was pending when the config changed no longer runs afterwards.
- Module name is now "QSYS QRC" 
- Added unit tests (vitest) for change group and connection status handling.
- Added a Node CI workflow that runs lint, and tests 
- Added a release workflow that builds the module and attaches the package to each published GitHub release.
- The Companion module checks workflow now uploads the built package as an artifact.
- The debounce options now use es-toolkit's own format. This changes no behaviour.

**V4.0.0**

- Feat: Update to API 2.2. Support Expressions in action and feedback options. Requires Companion `5.1` or greater
- Feat: Add custom composite elements for layered buttons: `Signal Meter`, `Value Dial`, `Centred Dial`, `Width Dial`, `Indicator` and `LED`
- Improvement: `Control.Set` `Ramp`, `Minimum` and `Maximum`, `Component.Set` `Ramp` and `LoopPlayer.Start` `Output` are number fields. Existing actions are upgraded
- Improvement: True / False dropdowns are checkboxes (`Mixer.SetCrossPointMute`, `Mixer.SetCrossPointSolo`, `Mixer.SetInputMute`, `Mixer.SetInputSolo`, `Mixer.SetOutputMute`, `Mixer.SetCueMute`, `Mixer.SetInputCueEnable`, `Mixer.SetInputCueAfl`, `LoopPlayer.Start` `Loop`). Left on their default they sent the string `"true"` rather than a boolean. Existing actions are upgraded
- Improvement: Aborting a running action drops its requests still waiting to be sent
- Improvement: Controls are not polled while no active core is connected, so a core going offline no longer fills the log with failed sends
- Improvement: Only controls in use are polled. A reply for a removed control, or a `Control.Set` learn, no longer adds a control to polling
- Improvement: `Fade color over control value range` logs a warning when the low threshold is not below the high threshold
- Improvement: Feedback control names are trimmed, and a feedback with no name yet is ignored
- Fix: `LoopPlayer.Start` sends the chosen `Mono` / `Stereo` channel. It was never sent
- Fix: `PA.PageSubmit` `Priority` defaulted to empty, which was sent to the core. It now defaults to `1`
- Fix: A connection that drops while it is being set up stays marked as down
- Fix: Host config fields validate the hostname or IP address
- Remove: `Change text to reflect control value` feedback, deprecated since `V3.0.0`. Use variables instead
- Deprecate: `Level Meter`, `Indicator` and `LED` feedbacks. Use the composite elements instead
- Chore: Use `Node 26`
- Chore: Update `@companion-module/base` to `2.2`, `@companion-module/tools` to `3.2`, `eslint` to `10`, `p-queue` to `10` and `companion-module-utils` to `0.6.1`
- Chore: Option definitions match their field types: no `regex` on number fields, `min` and `max` on every number field, and labels on static text
- Chore: Move the message queue and abort controller into the module class
- Chore: Tests for option definitions, upgrade scripts, composite elements and connection handling

**V4.0.2**

- Improvement: port config field is a number
- Fix: Record ramp, min and max options during record action
- Chore: move source to src/ folder
- Chore: update workflows
- Chore: update config files