All processes running under the framework need to extend the Supervisory.SupervisedThread abstract class.

The class must have a class dict called `_points_list` which details the points that this process will be observing and writing to. Below as an example taken from the PumpController.py logic routine contained in the sample directory,

```
_points_list = {
  'point_liquid_level':          {'type': 'ProcessValue',  'access': 'ro'},
  'point_run_pump_1':            {'type': 'PointDiscrete', 'access': 'rw'},
  'alarm_pump_runtime_fault':    {'type': 'Alarm',         'access': 'rw'},
  'point_run_pump_2':            {'type': 'PointDiscrete', 'access': 'rw'},
}
```
In the above example, the routine reads point_liquid_level and writes to two points and one alarm. 

The routine must override two abstract methods:
* `loop(self) -> 'None':` which contains the process control logic to be periodically executed.
* `config(self, config: 'dict') -> 'None':` in this routine, any variable initialization is done and any configuration parameters stored in the yaml description for this instance of the control routine are passed in the `config` dict.
