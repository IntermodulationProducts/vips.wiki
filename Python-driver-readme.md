In this document, we will try and give a high-level overview of what the ViPS driver does, the data structures used and how the different functions relate to each other. We recommend to first read through the ViPS Setup Guide page to get an understanding of what the instrument itself does before reading this document.

## Overall structure

The driver program is divided into several files that contain methods related to some particular concept. These are all found in the same directory as the main driver file, `Vivace_Pulse_Sequencer.py`. The files simply act as holders for methods and small data structure classes, but are not classes that need to be instantiated themselves. The one exception to this is the `Logger` class, an instance of which is kept in the main driver. 

The user’s actions in the instrument GUI result in calls to either `performSetValue()` and `performGetValue()`, which are both located in the main file, so these are the start of all execution chains in the driver.

If some method outside of the main driver needs access to any of the main driver’s data, an instance of the driver class is passed as the first argument (named vips) to the method in question. 

## Setting and parsing

Labber calls `performSetValue()` whenever the user has entered something into a field in the GUI or set a value through the Measurement editor. What we return from this function is what will actually be set into the field. This means that it is here we can do parsing and modification of the user’s input. If, for example, a field should only contain integer values (Labber only works with floats), we can take the float value the user entered in the GUI, truncate it to an integer, return it, and the user now sees that integer value in the field.

To let the driver know what kind of transformation should be done for a field’s input, we give the quant in question a comma-separated list of tags as its `set_cmd` in ViPS’s driver definition file. This way, you won’t have to specify behaviour for individual quants based on their names, and can instead give a behaviour for a family of fields by adding a `set_cmd` tag and defining its behaviour. The currently available tags are:

-   not_affecting_board: Tells the driver that the quant in question does not contain any information that will affect the pulse sequence. This means that updating this quant will not reset the driver’s state and fetched results, since there’s no need to talk with Vivace if this quant is updated. This is mainly used for the quants selecting which time trace to output.

-   time_string: The field is a string field that should contain a list of comma-separated times. A time value can be given in three forms: either only a double value, only a double value times an “i”, or a double value followed by a “+” and another double times an “i”. An example of an accepted input of three time values could be `4.3e-6+12E-9*i, 5e-5i, 1`. If the input is not parsed correctly, it will be returned with a leading “INVALID:” to notify the user that something is wrong with their formatting.

-   var_name: Used for the string fields where the user defines a name for a custom variable. The only valid characters in these fields are alphanumeric characters and underscores. Additionally, the first character cannot be a digit.

-   number_string: Signifies that a string field should only contain numbers.

-   list: If this is added to a string quant, then the field should accept multiple comma-separated values, the format of which is currently given by _time_string_ or _number_string_.

-   int: The field should only allow integer values. Performs integer truncation on the quant’s value.

-   quarter_value: The field should only accept values that are even intervals of 0.25e-9. Rounds to the nearest such value.

## Getting measurement data

`performGetValue()` is called whenever the user requests a value, either through viewing a trace, by manually requesting a value of a quant in the Measurement editor, or when a running measurement is requesting something to log. For non-trace quants, this method always returns their current value without any side effects. When a trace is requested, what happens depends on the `get_cmd` tag of the trace’s quant. The most important of these is the `get_result` tag, which tells the driver that the quant’s value is supposed to be fetched from Vivace. Whenever the driver receives such a command and does not already have up to date data fetched from Vivace, it will call the `perform_measurement()` function which will collect all the user set data in ViPS, assemble a set of function calls to the Vivace API in order to construct the desired pulse sequence, and tell Vivace to start a measurement. The results sent back from Vivace are stored locally in the ViPS driver. From there, we return the part of the results that the user requested. If we already have local results saved, we don’t need to talk to Vivace again and can just return the requested data immediately.

> Whenever it looks like the user is requesting a time trace that they have already asked for before, we have to assume that the user has made some change in another instrument and wants fresh data from Vivace. We use the `options` dictionary given by Labber along with which iteration the user is requesting to identify what request is identical to another. (If we only use iterations, then the driver cannot tell the difference between when a Labber measurement calls `performGetValue()` to log a time trace and when it fetches the same data in order to send it to some other instrument).

## Collecting instrument data

Before `perform_measurement()` can start issuing commands to Vivace, the driver has to amass all data entered in ViPS so far and use it to build its own representation of the pulse sequence. This is done in `setup_instrument()`. Some of this data is simply stored in variables, but a number of different data structures are also employed to hold some of the more complex information:

### Envelope templates

The envelope templates configured in the **Envelopes** section of ViPS’s GUI are collected and stored as dictionaries within a list by calling `get_template_defs()`. Index 0 holds template 1, index 1 holds template 2, etc. 

The layout of the dictionaries depends on the type of envelope. 

* For Long drive envelopes:

    * The keys _Base_ and _Delta_ hold the envelope’s duration data (in seconds); its initial duration and the rate at which it increases each iteration, respectively.

    * If the envelope uses Gaussian flanks, the key _Flank Duration_ contains the duration of the two flanks. In addition, the keys _Rise Points_ and _Fall Points_ contain the height values of the points that make up the two flanks. Only height data is stored, since spacing in time is determined by Vivace’s sampling rate.

* For all other templates:

    * _Duration_ holds the duration in seconds of this template. There is no delta because Vivace only allows long drive templates to have their durations updated.

    * _Points_ is a list of Y-values that makes up the shape of the template. There are no X-values saved because all Y-values are expected to be linearly spaced based on Vivace’s sampling rate. Since the sampling rate is 4 GHz, our template points are always 0.25 ns apart.

At this point, these envelope templates are not yet applied to Vivace. They will be set up once we know on which ports they will be needed. Thus we store these pulse definition dictionaries in `self.template_defs`, and `self.templates` will later contain the objects given by the Vivace API when we set up our envelope templates in it.

### Going through the port setup

Before we can start creating pulse definitions from the user’s setup, we go through all ports to save the port modes for them in a list of dictionaries. These dictionaries have a _Mode_ key which takes the values _Define_, _Disabled_ or _Copy_. For ports in copy mode, their dictionaries will also contain the _Sibling_ key, the value of which indicates which port is copied.

After we know which ports have pulses defined on their own, we’ll go through all those ports one after another and create an entry in a list of all pulse definitions (`self.pulse_definitions`) for each start time of a pulse definition. Each of these entries is a dictionary, with the following keys:

-   ID: A unique ID given to this dictionary.

-   Time: A tuple containing the pulse’s start time base and delta.

-   Port: Which port this pulse should be output on. 1-indexed.

-   Carrier: Which sine generator this pulse is connected to, indexed as 0 for None, 1 for 1, and 2 for 2.

-   Template_no: Which envelope template this pulse uses. 1-indexed.

-   Template_identifier: A class uniquely defining the template which this pulse will need to use on Vivace. Includes _port_, _carrier_, _template_idx_ (in the normal case this is the _template_no_), and the indices of any potential template matchings this pulse is conditional upon.

-   Amp: A list containing this pulse’s carrier wave amplitude scale values per iteration of the experiment. (In the case that the user has a sweep set up on amplitude, these values will differ, otherwise they will all be identical).

-   Freq: A list like Amp, but for carrier frequency.

-   Phase: A list like Amp, but for carrier wave phase.

In addition, we take the data contained in each pulse’s template definition and use it to set up envelope templates on Vivace through the `setup_template()` function (if that port’s generator does not already have that template set up). When Vivace sets up templates, it returns objects representing those templates that we need to use when we later tell it to output pulses. We store these objects in `templates`, a dictionary indexed by `TemplateIdentifier` objects (note that this dictionary is separate from `template_defs`, which holds point value data, not Vivace template objects).

When we go through the definitions of a pulse definition marked as a DRAG pulse, then we have to do a lot of things differently, through the function `calculate_drag()`. Four special templates will be calculated based on the pulse’s original template definition. These four will be set up on Vivace and the returned objects are stored in `templates`, but the `template_idx` values for these templates are offset by 1000 to distinguish them from the normal templates. The data points of the templates are saved in a special list called `drag_templates` for previewing purposes. Four pulse definitions are added to `pulse_definitions` instead of one, and they all contain the extra key DRAG_idx to identify them as part of a drag pulse and so that we can later fetch their corresponding templates.

### Sample windows

The timings for all sample windows are saved in their own list `sample_windows` through the function `get_sample_windows`. A sample pulse’s dictionary contains the following entries:

    ID: A unique ID given to this dictionary.

    Time: A tuple containing the pulse’s start time base, and delta.

Information about which ports the sample pulses are active on is stored as a simple list of port numbers (`self.store_ports`), and the sampling duration as a single value. These values have to be constant for a whole measurement due to API limitations, which is why they are not saved along with the dictionary entries. It means that we can also directly send the values to Vivace to lock them in for the measurement.

### Sequence validation

Before we venture onwards, we go through the list of all pulse definitions with `validate_pulse_definitions()` in order to make sure that the user has not set things up incorrectly. If we find any overlapping pulses, then they must be on different sine generators, have the same start time, same duration, and their amplitudes cannot sum to greater than 1 or less than -1. If any of this is not fulfilled, then we raise an error.

## Pulse copying

When a port is in Copy mode, it will not have its pulse definitions created at the same time as ports set to Define mode. Instead, pulse definitions of such ports are made in the function `copy_defs`, after the “normal” pulse definitions are done. As the name implies, `copy_defs` copies the pulse definitions from one port to another, based on the values recorded in `self.port_settings`. However, DRAG pulses are ignored (as they are already placed on a pair of ports), and copied definitions need to be modified slightly:

-   The copied definitions get new IDs.

-   The copied definitions' port values are updated to reflect which port they now belong to.

-   The user can specify phase and amplitude shifts when copying a port’s pulse definitions. These are applied to the copy.

We also have to set up the copied pulses' templates on their new port. 

If the port indicated as the sibling is disabled, or a copy itself, we raise an error.

## Look-up tables 🗿

The amplitude, frequency and phase parameters of pulses are not given directly to Vivace as part of its output commands; instead, these parameters are stored in structures known as _look-up tables_ (LUTs) that are prepared beforehand. Every port holds two LUTs: one for amplitude values and one that contains the frequency and phase values for each of the port's two sine generators. Both kinds have a pointer that indicates their currently active value (for the frequency/phase LUTs, a single “value” is made up of the two pairs of frequency and phase values). When a port's sine generators are started, their frequencies and phases are determined by the currently selected value pairs in their LUT. Similarly, when an envelope modulates an active carrier, the resulting pulse is scaled by the currently selected value of its port's amplitude LUT.

We set up each port's LUTs with the function `get_lut_values()` by going through a chronological list of outgoing pulse definitions on that port. To construct the amplitude LUT, we simply records each pulse definition's amplitude value (as long as that value has not been previously recorded), and store them in `self.amp_matrix`, which will later be sent to Vivace. Assembling the frequency/phase LUTs, which is also done in `get_lut_values()`, is a bit more complicated. This is because the two sine generators of each port share a position in their LUT. We need to know at which points in time the carrier generators are to be stopped and started in order to step to a different pair of frequencies and phases for both generators. We also need to know what frequencies and phases are required during each of those periods. In addition, pulses that share frequencies should be synchronised in phase to each other, and the user-given Phase parameter should shift the pulse relative to that synchronised phase.

The algorithm used by `get_lut_values()` to determine what frequency/phase values each generator will need, and how long it can be run before it needs to be restarted with a different set of parameters, is described below.

This next section might be confusing when read in one go. By reading it and looking at the `get_LUT_values()` function at the same time, things hopefully makes more sense.

The algorithm starts by working with two “open slots” (`latest_fp_1` and `latest_fp_2`), corresponding to the two sine generators, in which we record what freq/phase values each generator will need next. As the algorithm steps through each pulse definition chronologically, it calculates what freq/phase value that pulse needs. If the `latest_fp_x` value for the generator of that definition does not have a value, then it is assigned a tuple containing these freq/phase values and the algorithm moves on to the next pulse (at this point, that `latest_fp_x` value represents the first values this generator needs). If the next pulse is on the other generator, its values will fill the other `latest_fp_x` variable. If the next pulse has the same parameters as one that has already been recorded in one of the `latest_fp_x` variables, the algorithm can ignore it, since it will not require a restart of the carrier generator. However, once we get to a pulse that needs freq/phase values that are different from those that are currently recorded in that generator’s latest_fp, then it is recorded that a generator restart has to happen at the start of this pulse, and the generator’s `latest_fp_x` is overwritten with these new parameters. The other `latest_fp_x` is reset to none because we do not yet know what values the other generator will need next, and we are already “done” with the previous set of values.

Throughout this process a list of `carrier_changes` is made, which contains the time at which a carrier should start, along with a pointer to which frequency and phase values it needs at that time.

### Phase synchronization

If two pulses on the same port are ever using the same carrier frequency, they should be in phase with each other for that iteration. This means that we need to overwrite the user-given phase value(s) for all pulses except the first with new phase values that make the pulses sync up. The new phase values are calculated during the LUT setup, which also updates the Phase lists within the global pulse definitions. 

## Template matching

WARNING: Template matching works differently now to when this documentation was written, parts will be outdated

Template matching is an operation performed in Vivace where an incoming pulse signal is compared against a user-given template of a pulse. The incoming pulse is digitised and then multiplied, point by point, with the template. Finally, the products are summed to produce a real value as the result of the match. If the template is similar to the pulse, the match will result in a high value, while a poor fit will give a low or even negative result.

If the user has set up any template matches in ViPS, these will be handled by the `get_template_matching_definitions` method. First off, this method will ensure that each defined template match is correctly defined, such as making sure that the selected ports are enabled, checking that the full matching happens during a sampling window, and verifying that the given pulse frequency matches up with an actual pulse.

At the moment, Vivace does not perform any downconversion of the sampled signal before digitising and template matching. This means that in order to match our desired shape with the signal, we need to upconvert our template to match the signal’s frequency. Furthermore, we also adjust the upconverted template to match the signal in phase. To match both the I and Q quadrature, we actually create two of these templates per port, one upconverted with a cosine wave for I, and a sine wave for Q. The templates of the optional second port will also have to be phase-shifted by the same amount as the ports themselves are shifted (plus the additional phase adjustment quant value). This means that we end up with either 2 or 4 unique templates for one matching, depending on if one or two ports are used.

Once we have the correctly adjusted templates, we call the Vivace API function `setup_template_matching_pair` for each of them. The objects returned by this function will be used later to obtain the results of the matches, so we store them in the `template_matchings` list.

Once the matches have been set up in Vivace through `setup_template_matching_pair`, the matches will be carried out automatically. We fetch the results of any performed matching at the same time as the regular signal traces and store them in `match_results` through the function `get_template_matching_results`. match_results is a list containing a tuple for each matching. These tuples contain a list of I results and a list of Q results. If a matching only used one port, then these will just be the results of the two set up template matchings on Vivace, but if two ports were used, then the results from all four matchings will be combined to create the two lists. The values of the matches are also multiplied by match duration as requested. We don't know what this accomplishes.

If the user requests a trace of template matching results, we take out the results for the requested matching, and then combine the results for the I and Q matches together in the form of complex numbers, where the I results are the real parts and the Q results are the imaginary parts. These complex numbers are returned, in the form of a complex trace, to the instrument. 

## Sending it all to Vivace

After we have gathered all the user’s setup into data structures (i.e. finished `setup_instrument()`), we are now ready to actually apply everything to Vivace. The first step is to send over our local LUTs to Vivace, which is done with `apply_LUTs()`. This method does not do much more than just that, along with some error handling. The more interesting part is `setup_sequence()`, where we convert our pulse definitions into API calls which make Vivace output envelopes and carrier waves.

To start, we schedule the carrier waves. We do this in the function `setup_carriers()` by stepping through the `carrier_changes` list and telling the generators to step to the correct index at each start time, and run until the next scheduled change.

For the envelopes, we step through every iteration, and then handle each pulse definition within that iteration by passing it to `setup_pulse()`. For each such pulse, we use all the stored data to calculate what and when we need to output. We make sure to track the time at which each pulse ends (`latest_output`), so that we can step in the LUTs in preparation for the next pulse as early as possible. We do this because there is a slight delay between stepping in a LUT and the carrier wave changing (although with a recent update to Vivace this is no longer any significant amount of time).

The final thing we do is to tell Vivace to execute all the commands it has been given, and then store the results that we get back. The results is given as a matrix of the form [sample windows]×[ports]×[values].

## Previewing features

Apart from output time traces, there are two other things the user can get. They can ask for a preview of a specific template number, in which case we simply run the code needed to construct the template_defs, then construct a time trace from the template definition of the specified number through `get_template_preview()`. They can also request a preview of the entire pulse sequence set up on a given port, and for a given iteration. We construct this in `get_sequence_preview()` by running all of `setup_instrument()` to build the data that we would send to Vivace, but we instead use it to simulate our own time trace for the given port and iteration.

## Debug features

When logging is enabled in the instrument, every call to a Vivace method will be logged by an instance of the lgr object stored in the main driver and written to a file in the user directory. You can optionally specify a path for the file within the user directory.