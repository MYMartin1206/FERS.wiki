## Introduction

This page documents the use of the FERSXML file for defining the main parameters and simulation objects in a FERS simulation.

## Simulation Parameters

An example of this section of the FERSXML file is shown as follows:

```bash
<parameters>
  <starttime>start_time </starttime>
  <endtime>end_time</endtime>
  <c>speed_of_light</c>
  <rate>export_sampling_rate</rate>
  <export csv="(bool)" binary="(bool)" csvbinary="(bool)"/>
  <interprate>cw_interpolation_rate</interprate>
  <randomseed>seed_for_PRNG</randomseed>
  <adc_bits>number_of_adc_bits_to_sim</adc_bits>
  <oversample>oversampling_ratio</oversample>
</parameters>
```

**Notes:**
* **oversamplingratio** > 1 or = 1(no oversampling)
* **"(bool)"** must be either "true" or "false" wherever it is used

## Timings

A timing clock is added into the simulation as follows:

```bash
<timing name=clock_name synconpulse="(bool)">
  <frequency>clock_freq</frequency>
  <noise_entry>
  <alpha>alpha_value</alpha>
  <weight></weight>
  </noise_entry>
  <freq_offset>frequency_offset</freq_offset>
  <phase_offset>phase_offset</phase_offset>
</timing>
```

**Notes:**
* If ```synconpulse```="true", the timing error will be reset at the beginning of a new pulse
* The ```freq_offset``` node can be replaced with ```randomfreqoffset```, and its value will be the standard deviation
* The ```phase_offset``` can be replaced with ```randomphaseoffset```, and its value will be the standard deviation
* If ```clock_freq``` is not specified, the clock frequency will default to the system sampling frequency ```rate```

## Antennas

Antennas are added into the simulation as follows:

```bash
<antenna name=antenna_name pattern=gain_pattern>
  <efficiency>ant_efficiency</efficiency>
</antenna>
```

If ```ant_efficiency``` is not specified, unity (a value of 1) is assumed. Additionally, ```gain_pattern``` supports the following modes:
* An isotropic pattern: "isotropic"
* A sinc pattern: "sinc", which requires "alpha", "beta" and "gamma" child nodes
* A parabolic pattern: "parabolic", which requires a "diameter" child node
* A Gaussian pattern: "gaussian", which requires "azscale" and "elscale" child nodes to set the azimuth and elevation angles respectively
* CSV file: ```<antenna name=antennaname pattern="file" filename=nameoffile+".csv">```
* FERSXML file: ```<antenna name=antennsname pattern="file" filename=nameoffile+".fersxml">```

## Transmit Pulse

A transmission pulse is added into the simulation as follows:

```bash
<pulse name=pulse_name type=model_type>
  <power>pulse_power</power>
  <carrier>carrier_freq</carrier>
</pulse>
```

Note that, if ```type```="file", include "filename=nameoffile" as an attribute.

## Transmitters

A transmitter is added into the simulation as follows:

```bash
<transmitter name=trans_name type=trans_type pulse=pulse_name antenna=antenna_name timing=clock_name>
</transmitter>
```

**Notes:**
* Supported transmission types (```transtype```) are "continuous" and "pulsed"
* ```pulsename``` is the name of the pulse that is to be transmitted, and must be associated with a pulse that is defined within the current simulation environment
* If the transmission type is pulsed, then a "prf" child node must be included to specify the pulse repetition frequency
* ```antennaname``` sets the transmission antenna to the one in the simulation environment with the given name
* ```clockname``` associates the transmitter with the specified timing clock
* The pulse repetition frequency will be rounded down to an even number of samples

## Receivers

Standalone receivers are added into the simulation as follows:

```bash
<receiver name=receiver_name type=trans_type antenna=antenna_name timing=clock_name nodirect="(bool)" nopropagationloss="(bool)">
  <window_skip>skip_time</window_skip>
  <window_length>receive_window_length</window_length>
  <prf>pulse_repetition_freq</prf>
  <noise_temp>receiver_temp</noise_temp>
</receiver>
```

Note that ```pulse_repetition_freq``` and ```skiptime``` will be rounded down to an even number of samples.

## Monostatic Radars

A monostatic radar is added into the simulation as follows:

```bash
<monostatic name=mono_name type=trans_type antenna=antenna_name pulse=pulse_name timing=clock_name>
  <window_skip>skip_time</window_skip>
  <window_length>recv_window_length</window_length>
  <prf>pulse_repetition_freq</prf>
</monostatic>
```

Note that these systems have the same properties as that of both a receiver and a transmitter, as defined previously.

## Targets

Targets are added into the simulation as follows:

```bash
<target name=target_name>
  <rcs type=rcs_type>rcs_value</rcs>
  <model type=model_type></model>
</target>
```

The supported ```rcs_type``` is currently only "isotropic", while ```model_type``` can be set to either "constant", "chisquare", or "gamma". If either of the latter two models is used, specify the desired standard deviation as a child node of "model" with handle "k". Also note that ```rcs_value``` must be greater than zero.

## Platforms

All simulated objects (radars, transmitters, receivers, and targets) should be attached to a ```platform``` node. These objects will change their position and orientation as defined by the platform’s rotations and translations. Multiple simulation objects can be attached to a platform by including them as child nodes under the ```platform``` node.

An example is shown as follows for multiple position translations using waypoint coordinates:

```bash
<platform name=platform_name>
  <motionpath interpolation=interpolation_type>
   <positionwaypoint>
    <x>x_position_0</x>
    <y>y_position_0</y>
    <altitude>altitude_0</altitude>
    <time>time_0</time>
   </positionwaypoint>
         .
         .
         .
   <positionwaypoint>
    <x>x_position_N</x>
    <y>y_position_N</y>
    <altitude>altitude_N</altitude>
    <time>time_N</time>
   </positionwaypoint>
  </motionpath>
</platform>
```

The following can then be used to define a platform's rotation via fixed rotation rates in azimuth and elevation:

```bash
<platform name=platform_name>
  <fixedrotation>
   <startazimuth>initial_azimuth_angle</startazimuth>
   <azimuthrate>azimuth_angular_velocity</azimuthrate>
   <startelevation>initial_elevation</startelevation>
   <elevationrate>elevation_angular_velocity</elevationrate>
  </fixedrotation>
</platform>
```

Finally, rotations can also be mapped via waypoints as shown:

```bash
<platform name=platform_name interpolation=interpolation_type>
  <rotationwaypoint>
   <elevation>elevation_angle_0</elevation>
   <azimuth>azimuth_angle_0</azimuth>
   <time>time_0</time>
  </rotationwaypoint>
         .
         .
         .
  <rotationwaypoint>
   <elevation>elevation_angle_N</elevation>
   <azimuth>azimuth_angle_N</azimuth>
   <time>time_N</time>
   </rotationwaypoint>
   </platform>
```

Note that these azimuth and elevation values correspond to the boresight angles for a radar, transmitter or receiver that is attached to a platform. Also note that the supported interpolation types (```interpolationtype```) are "linear", "cubic", and "static.
