# ViPS setup guide

The *Vivace Pulse Sequencer (ViPS)* is used to set up a sequence of pulses of different shapes and types, which will then be outputted by Vivace. Results are returned to ViPS based on where and how you have defined sampling pulses. These different sampling windows can be extracted via the **Port [1-8] - Time trace** output variables.

When setting up a pulse sequence, you will work within a single _trigger period_, which is a period of time you decide yourself through an instrument setting. Along with defining the shapes, lengths, frequencies etc. of the pulses to be emitted, you will have to specify when in time these pulses should be emitted within this trigger period. One of these trigger period sequences will be outputted back to back for every _iteration_ in the setup. Iterations are based on the value of the **Iterations** setting in the section **General settings**. In each one of these iterations, the defined sequence will be modified in the following ways: 

- If you have set up a sweepable pulse to sweep over amplitude scale/frequency/phase, it will use the next value in every iteration.
- Some start time and duration fields in the instrument allow you to enter a base time and a time delta. During the first iteration the start time/duration will be equal to the base, but for every iteration thereafter, it will be increased by the delta value. Example: the start time string “24+6*i” has a base time of 24 and a delta of 6, and it would thus be output at the time 24 in the 1st iteration, 30 in the 2nd, 36 in the 3rd, etc.

> Within these time string fields, values can be given in an arbitrary order, and can be preceded by either a + or - for addition or subtraction respectively. The “i” delta identifier can be given with or without a preceding “*”. So an example of a valid string is “-12e-4i+2e3+20e-4*i”, resulting in a value with a base value of 2 000 and a delta value of 0.0008.

We’ll now go through all the sections and settings within ViPS and explain what effects they have upon a measurement.

## General settings

As the name implies, this section lets users perform general instrument configuration that affects the whole measurement.

![General settings image here](blob:https://qtl-team.atlassian.net/800a72e5-12db-4fdc-9016-1e5563e6f44b#media-blob-url=true&id=e2615b2a-89b6-4df2-8558-9c41000b1ef3&contextId=304283657&collection=contentId-304283657)

**Number of averages** specifies the number of times the total measurement will be repeated and averaged over (using interleaved averaging). This value has no impact on the number of iterations.

**Trigger period** sets the length in seconds of one iteration of your measurement.

**Iterations** sets the amount of times your defined pulse sequence should be repeated. For more info on what effect this has, see the introduction.

When requesting a time trace for a specific port, ViPS can only give you one at a time. Thus you will have to use the **Time trace output selection - Iteration** and **Time trace output selection - Sampling pulse** settings to specify which one you want to get. The **Iteration** setting specifies that you are interested in a sampling window from that iteration. The **Sampling pulse** setting specifies which sampling window you want to look at within that iteration, in the case that you have set up multiple sample pulses within one trigger period.

> If the same trace (same values for **Iteration** and **Sampling pulse**) is requested more than once, then ViPS will perform a new measurement through Vivace to get new data. To receive all data from a single measurement, make sure to ask for every trace only once, easiest done through a double value sweep of the output selection quants in a Labber measurement.

## Defining custom variables

If you are going to use the same value multiple times to set the start time or delay for a pulse, you might wish to define a variable to hold that value. These can then be inserted in any field that lets you specify base and delta values (see example). The variable’s value can be used both as a base and a delta value. 

> Labber does not support the modification of string values in the step sequence of a measurement. By using custom variables in your start time string, you can instead modify the **Value** field of the variable in question to circumvent this issue.

Variable names have to follow the following rules:

- Names can only contain alphanumeric characters (A-Z, 0-9) and underscores ( _ ).

- Names cannot start with a digit.

When using a variable as a delta value in time strings, the “i” identifier has to be preceded by a “*”.

## Envelope template configuration

The concept of _Envelope templates_ is at the core of pulse sequence definitions in ViPS. The shape and duration of every pulse is determined by its envelope template. Up to 15 distinct envelope templates can be defined, and a single template can be reused for as many pulses as necessary. Once defined, a template is later referred to by its number.

The currently selectable envelope shapes are:

-   Square - A constant 1 over the given duration.

-   Long drive - A constant 1 over the given duration, with some extra features when compared to Square. (See below)

-   Sin2 - A squared sine wave from 0 to π, stretched over the given duration.

-   SinP - A sine wave from 0 to π, stretched over the given duration and raised to an arbitrary power. When this is selected, an extra setting appears for setting the value of P.
-    Sinc - The shape of the _sinc_ function, within a range given by the user. 

-   Triangle - A linear increase from 0 to 1 over half the given duration, followed by a linear decrease from 1 to 0 over the second half of the duration.

-   Gaussian - A centered gaussian curve, truncated at sigma standard deviations to each side, then stretched out to fit the given duration. Sigma is given through a setting appearing when _Gaussian_ is selected.

-   Cool - A sine wave from 0 to 4π, multiplied by a triangle wave.

-   Custom - An arbitrary pulse defined in another instrument. 

The _Long drive_ type supports shifting pulse duration based on the iteration in which the template is outputted. In addition, long drive templates gives the option to enable a Gaussian rise and fall. This means that those pulses will rise from 0 to 1 over a given duration and later fall down to 0 over the same duration. The total time of the template, including rise and fall, will still be the value given in the **Duration** field.

> Vivace has a limitation such that each port has 16 slots for templates, divided into 8 for each of a port’s two carrier generators. If a template has a duration longer than 1.024E-6 seconds, it will be split up and occupy an additional slot (so a template of length 2.5E-6 s would occupy 3 slots). Long drive is exempt from this behaviour; it will never occupy more than one slot regardless of length. However, long drives set to use Gaussian flanks will require (at minimum) 2 additional template slots used by the rising and falling flanks.

### Zero-padding
Pulses can only be outputted on even-numbered nano second values, so in order to more finely set a pulse’s start time, you can use the zero-padding feature. This will extend a given template with an amount of leading zeroes such that the template “shifts” the given length in time to the right. So if you want to output a pulse starting at 51.5 ns for a 100 ns duration, you would enter a duration value of 100 ns, a zero-padding of 1.5 ns, and then schedule the pulse’s starting time at 50 ns. Keep in mind that pulses cannot partially overlap; it is not possible to have a different pulse end at 51.5 ns just as your zero-padded pulse starts “for real”. The leading zeroes will cause an overlap in the period from 50 ns to 51.5 ns, and ViPS will give an error. 

### Custom templates

If none of the predefined envelope shapes work with the type of pulse you wish to send, you can supply your own. By setting the envelope shape to **Custom 1** through **Custom 4**, you let the board know that it will receive a waveform from another instrument. Use the Signal connections feature in Labber’s Measurement Editor to link together some waveform generator with ViPS's **Custom template [1-4]** inputs.

Note that even though this custom input is referred to as an _Envelope shape_, you can use this feature to feed in any form of pulse, for example an upconverted pulse. The board can then output this pulse if you define a pulse to use this “envelope” with a carrier frequency of 0 Hz. Keep in mind that such pulses cannot then have their phases modified at all since there is no carrier wave to shift.

## Pulse sequence setup

ViPS’s main purpose is to set up a sequence of pulses to be outputted with Vivace. These pulses are configured on a per-port basis using the **Port [1-8] sequence** sections of the instrument interface. 

### Pulse setup

A pulse sequence consists of a number of _pulse definitions_, and the standard way of defining them is by setting the port’s mode to _Define_. Up to 16 of these pulse definitions can then be made on a single port, but the same pulse can be used multiple times by giving it multiple values for **Start times** (see image to the right). A pulse also needs a **Template** (see section _Envelope template configuration_ above), and values for **Amplitude scale**, **Carrier frequency**, and **Phase**. Phase is given on the form of π radians, such that an input value of 0.5 is interpreted as π/2 rad.

> The phases of individual pulses' carrier waves are currently synchronised to the starting time of the first pulse in the iteration of the same frequency. The **phase** value of a pulse definition will shift the carrier wave’s phase in relation to this synchronised phase. This can be changed such that all pulses are synchronised to the starting time of the current iteration instead, by swapping the phase sync setting in **General Settings**.

If you want to output several identical pulses one after another, you can make use of the **Pulse repeat count** setting instead of specifying multiple starting times. The default value is 1, which will out put one pulse for every start time in the **Start times** as normal. By increasing the value of **Pulse repeat count**, additional copies of those pulses will be output immediately after the preceding pulse has ended.

Vivace has two sine generators per output port. For each pulse defined in ViPS, you can select which of these it should use by selecting either 1 or 2 from the **Sine generator (DRAG)** dropdown. If you select None, the pulse will not modulate with either, and will only consist of its envelope. Phase sync will only be carried out among pulses that share a sine generator. If two pulses on different generators have the same starting times and durations, they will be added together to form a single pulse. 

> When pulses are added together, the sum of their amplitude scale cannot exceed 1, or an error will be given by Vivace.

> If pulses on different generators only overlap partially, this will result in an error.

The sine generators can also be used to set up DRAG pulses, by setting the dropdown to _DRAG_. See section _Setting up DRAG pulses_ below for an explanation.

The **Sweepable parameter** dropdown allows the user to decide which parameter, if any, should change over iterations. The three selectable parameters are _Amplitude scale_, _Carrier frequency_ and _Phase_. You define the chosen parameter's value range with some new fields that appear below the usual amplitude, frequency and phase fields. You can choose three different **Sweep format**s, which determines how the sequence of values is defined:

-   Linear: Start-End - This format allows the user to construct a linear sequence of values spanning from **Start** to **End** with length equal to **Iterations** (in _General settings_).

-   Linear: Center-Span - Lets the user construct a linear sequence of values with length equal to **Iterations** centred on the **Center** value, and ranging from (**Center** minus **Span**) to (**Center** plus **Span**). 

-   Custom - Lets the user enter exactly **Iterations** number of comma-separated values to form their own sweep sequence (gives an error if the wrong number of values is entered).

> Pulses can only start at even-numbered nanosecond values. If you for example try to start a pulse at 53 ns, it would arbitrarily be output at either 52 or 54 ns. Thus scheduling a pulse at an odd starting time will result in a ViPS error.

> If you set a pulse’s carrier frequency to 0, only the pulse’s envelope (given by the **Template**) will be outputted. The values of **Amplitude scale** and **Phase** will have no effect (since they only apply to the carrier).

### Copying pulse definitions

If you want to define a pulse sequence that is output over a pair of ports, start by configuring the pair’s pulse sequence on one of the ports, then select **Copy** from the **Mode** dropdown box for the other port. Doing so will let you select a port to copy all pulse definitions from, as well as specifying phase and amplitude shift (either negative or positive) to apply to all of these pulses for this port. 

> Ports cannot copy definitions from ports that do not have any pulses defined, or ports that are copies themselves.

### Setting up DRAG pulses

To use Derivative Removal by Adiabatic Gate (DRAG) pulses, you will select the _DRAG_ option for the **Sine generator (DRAG)** setting within a pulse definition, as it will need to use both sine generators on two separate ports. You will thus also need to specify which other port the DRAG pulse should apply to, as well as DRAG scale and DRAG detuning frequency. DRAG pulses are ignored by port copying described in the previous section.

## Sampling configuration

When you want to define how to sample, simply enter when to start sampling within each iteration in the **Start times** field. This field also allows you to give multiple starting times (separated by comma) if you wish to sample multiple times in a single iteration. 

> Please be aware that placing multiple sample windows too close together will cause the output from both to be reduced to nothing but noise. In general, we recommend a minimum distance of at least 1 µs between windows.

The length of each sample window is set with the **Duration** field. Every window needs to be of the same length, due to hardware limitations.

Finally, check the boxes corresponding to the ports you wish to sample on. The results of sampling on port [1-8] will be output on trace **Time trace [1-8]**. Use the fields **Iteration** and **Sampling pulse** under **Time trace output selection** in **General settings** to adjust which particular sample pulse from that port you wish to view.

## Template matching

WARNING: Parts of the template matching section in ViPS has been reworked since this documentation was written, some parts are outdated.

ViPS also supports matching a template to the readout. By supplying a template and a period of time that falls within a sampling window, Vivace will calculate a complex point as output for the matching, where the real part is calculated by multiplying the points of the time window with the points of the template (modulated with a cosine wave matching your pulse), then averaging those points. The imaginary part is calculated the same way, but the template is modulated by a sine wave instead.

The base template to be used for the matching can be set through the **Template** quant, which contains a few basic shapes as well as the same custom template values that can be used in the templates section of ViPS.

The **Matching start time** and **Matching duration** quants signify when in time the matching should start and how long the matching template should be. This value will most likely have to be quite a bit later than the scheduled output time of your pulse, due to delays between the pulse emission and the sampling. Study the time trace to identify a good sampling start time.

> The entire duration of the matching must occur within a sampling window.

The ports where your pulse data can be sampled should be set up in the **Sampling I port** and optionally **Sampling Q port** quants. If your pulse is sent on two ports, then it is possible to set up a matching for both ports. ViPS will then still return only one complex point, but use the matching data from both ports to reject some noise.

In order to make sure that the matching template is modulated by the correct carrier waves, some info about the pulse to be matched has to be supplied. The port(s) on which it is output is selected via **Pulse I port** and **Pulse Q port**. The pulse’s start time, frequency and phase is needed to make sure that the carrier waves have the correct frequency and phase synchronisation. 

> If you want to use two ports for the matching, pulse port Q has to be set up as a copy of pulse port I in the pulse sequence setup.

The carrier waves for the Q port will automatically add the phase shift set up for that port copy, but if some additional phase adjustment is needed, it can be added with the **Q port phase adjustment** quant.

By default, the matching templates scale from 0 to 1, with the highest point of the template always being a 1. With the **I/Q port amplitude scale multiplier** fields it’s possible to scale the templates down by multiplying the entire template with any value between 0 and 1.

ViPS will perform (no. of iterations) × (no. of averages) matches for each defined template matching. Each of these will results in a single complex value, and all points for a specific matching can be viewed through the **Template matching results [1-8]** traces. These traces can then be broken down into histograms through Labber’s Log viewer. An average of every match result is also given in the form of a complex scalar. Due to limitations in Labber, this value has to be visible in the GUI, but cannot be edited.

## Previewing

You can preview the pulse sequences you set up by starting the instrument and viewing the **Pulse sequence preview** trace. This will display all pulses that are going to be outputted over the course of the iteration selected in the **Preview iteration** field. If you do not wish to view the whole trigger period, you can check **Enable preview slicing** and specify a time slice of the iteration to view. You can also confirm the position and duration of your sample pulse(s) by checking **Preview sample windows**. Doing so will display them as square pulses with an amplitude of -0.1. Note that if a sample pulse overlaps an output pulse with this mode enabled, the output pulse will be hidden during the sample pulse’s duration.

You can also preview individual envelope templates by viewing one of the 
**Preview template [1-16]** traces. As these are only previews of the envelope itself, they will not show how it looks when modulated with any carrier wave. 