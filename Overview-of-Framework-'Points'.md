# Points
## Definition of a Point
A point is a variable that relates to a real world value (e.g. the level of liquid in a tank, the state of a switch, RPM of a motor, line voltage, etc.). A point carries with it a bunch of additional information (trustworthiness of the value - quality, time that the value was last updated, if it's currently forced by a programmer, etc.) that useful for control of the system in addition to the actual value of the point.

## Types of Points
The framework provides the following point types:
* Discrete (PointDiscrete) represents a two state device (e.g. a switch)
* Analog (PointAnalog) represents a continuously variable value (e.g. liquid level, pressure, etc.)
* Enumeration (PointEnumeration) represents an n-state (n>2) device (e.g. Hand-Off-Auto switch, etc.)
* Dual analog (PointAnalogDual) wraps two analog points to produce a more reliable measurement by ensuring averaging the value of the two, and alarming on a mismatch.
* Process value (Process Value)  wraps a single analog point (or dual analog), and associates it with a number of useful constructs such as analog alarms, display limits, and related points. 

## Reading and Writing to Points
Points are available for reading by all control routines and are writable/owned by only a single control routine, (i.e. a producer-consumer model). Typical applications could be:
* An I/O routine owns an analog point representing a tank pressure and that pressure is read by various control routines.
* A control routine owns a discrete point that represents the value of a switched output, and an I/O routine reads that value, and controls a relay to match the value of the point.

It is also possible for a non-owner routine or HMI process to 'request' a value for a point, the owning process is then able to evaluate and either accept or reject the request (e.g. for setpoint control or selection of an operating mode).