This page discusses various items that we are considering for deprecation/change in semantics. This list is not final, and will be continuously updated.

## Things removed when compiling with SIMICS_API=7 or newer

* Proxy attributes -- Generated attributes that act as synonyms for backwards-compatibility. `device.bank.b.attr` has the proxy attribute `device.b_attr`.
* Proxy port interfaces -- Old-style interface ports that are registered as alias to interfaces on port objects, for backward compatibility. I.e., `device.ports.p.signal.signal_raise()` is an alias for `device.port.p.signal.signal_raise()`. These will not be generated with API version 7.
* Backwards checkpoint compatibility -- `dmllib.h` contains plenty of convoluted logic to handle old representations of various checkpointed state, such as events posted by after. Such logic should guarded by the Simics major version, rather than API version -- there is no need to support old Simics 6 checkpoints in new Simics 7 versions.
* `--strict-int` and `--strict-dml12` -- always enabled with API version 7 (matters only for DML 1.2)
* Warnings for swapped log level and log group in `log` statements will be enabled by default with API >= 7 

## Things removed when compiling with SIMICS_API=8 or newer
* It is possible that the implementation conditional imports will require some incompatible changes
* `connect` objects: remove support for port interfaces, changing the allowed representation from `o|[os]`/`o|[os]|n` to `o`/`o|n`. Removing this with API=7 is problematic since DML devices may still have to communicate with (often non-DML) devices where some interfaces only are exposed over legacy ports.
* DML 1.2
