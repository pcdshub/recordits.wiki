Ideas
-----

Conditions:
* Configuration written in some text format
    - Parsed by the recordits condition chief
* lightpath up to device included by default
* User-specified calculations and comparisons
    - Comparisons
    - State checks
    - Thresholds / relative/absolute tolerances
    - Alarm checks?
    - Additional pre-defined functions?

The chief
---------
* Parses the configuration file
* Provides a heartbeat for IOCs
* Evaluates conditions
* Updates the condition value PVs on IOCs

PV ideas
--------

* Conditions stored by EPICS PVs
* Additional `$(Base_PV):RecordIts` mirrors the original `$(Base_PV)` value
    - Archived only when gated by `:Valid` PV
* Single `caput` desirable to update validity, but introspection desirable as well
* Unsigned int32 value used as a bit field would allow for 32 conditions
    - Can be fanned out to 32 individual records along with user-friendly descriptions

Something like:

* `:Heartbeat` - chief heartbeat indicator (i.e., Python is still running)
* `:RawCondition` = `0b0110` fanned out to:
    - `:Condition0` = `0` ; `.DESC` = `Light path to DeviceName`
    - `:Condition1` = `1` ; `.DESC` = `PV1 <= threshold, and not in alarm state`
    - `:Condition2` = `1` ; `.DESC` = `PV2 >= threshold, and not in alarm state`
    - `:Condition3` = `0` ; `.DESC` = `PV == 'state1'`
    - `:Condition4` = `1` ; `.DESC` = `Unused`
* `:TimedOverride` = `0`
    - Override time in seconds, cleared if chief heartbeat gone
* `:Valid` = `0` (`(0 and 1 and 1 and 0 and :Heartbeat) or :TimedOverride > 0`)