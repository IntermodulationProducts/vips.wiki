This document will go over how to set up and perform a Vivace measurement in Labber using ViPS and the Digital Demodulator.

## Step 1 - Instrument setup 🎻

The first thing you will want to do is set up your experiment using an instance of ViPS running on the instrument server. By doing your setup there with the instrument running, you can get a live preview of your pulse sequence as you set it up. If you do not know how to set up a measurement in ViPS, please see the ViPS Setup Guide.

## Step 2 - Initial measurement setup 🏗
Open up the Measurement Setup program and create a File → New Configuration if a previous one is still loaded. Click the “Add from server” button and add your pre-configured ViPS instrument from the server. 

## Step 3 - Instrument channels 🌊

“Channels” is the name Labber gives to every configurable parameter of an instrument. The **Channels** section of the Measurement Setup window contains a list of the instruments that are to be part of the measurement, along with some of their parameters. From this list, you can select which values to log and which to step over during the course of your measurement. If you cannot find the parameter you are looking for, right-click the instrument’s name and select **Add channel…** to view a complete list of parameters in the instrument. 

If you want to change a value of any channel, you have four ways to do it. 

-   Update them in the channels list by double-clicking them and giving them a new value. 

-   Double-click the instrument name to edit values through the same GUI used on the instrument server, but you might need to click the Set Config button to save your changes. 

-   Edit the instrument in the instrument server again, but then you will have to remove the instrument from your measurement and add it again.

-   Drag a channel over to the step sequence and give them a value there. This will only then apply once the measurement is started.

## Step 4 - Logging 🌳

In the lower half of the window’s right side is a section called Log channels. Drag any channels that you wish to measure to this section. Typically, the different Port [1-8]: Time trace channels go here.

## Step 5 - Stepping 👠

On the right side in the Measurement Setup window is a section called **Step sequence**. When performing a measurement with the FPGA board, this section will mainly be used for two things. The first and most important is to have the channel **Index of displayed time trace - iteration** (and/or **Index of displayed time trace - Sampling pulse**) sweep over the iterations in your experiment setup, so that Labber will fetch a trace for each iteration. The second thing you can do is to add individual channels and set single values for them. Doing this will set that value to the channel at the start of the measurement and also record these channels in the log of your measurement. Doing this is optional, assuming you set everything up correctly already in step 1.

> You can also set up channels other than the **Index of displayed time trace - iteration** as a step sequence, but be aware that every time a value is updated, the instrument will need to receive a new set of results from the board. Labber always sweeps values from top to bottom in the step sequence list, so make sure that the Index of displayed time trace - iteration is always on top, or you will perform many more measurements than necessary.

## Step 6 - Run! 👟📈👟🏁

The last thing to do is give your measurement a name, and then click the **Run Measurement** button in the top right. If everything goes well it will save your output as a log, available for viewing in the Log Browser program. 

## Linking with other instruments ⛓

Clicking the Signal connections button will open up a panel near the bottom of the window that lets you connect channels from different instruments. In the case of ViPS, this is mostly useful when feeding in a custom envelope template (by linking some waveform generator’s output with a **Custom template [1-4]** channel) or to pass along the board’s output (the **Port [1-8]: time trace** channels) to some processing instrument like the Digital Demodulator.