This page provides brief instructions on using the OnlyT meeting timer software. It runs on Windows 10 and requires .NET framework 4.6.1

# Installation

Download and run the [OnlyTSetup.exe](https://github.com/AntonyCorbett/OnlyT/releases/latest) file. OnlyT doesn't install system DLLs, register files or otherwise mess with your system. When installation is complete, run OnlyT from the desktop shortcut or Windows Start menu.

# Configuration

## In Brief

Optionally select a Timer window in the Settings page - this is used to project the timer on a display that is facing the speaker.

## In Detail

This section describes each of the settings in detail.

**Monitor** - OnlyT lists all of the display devices attached to your PC. Select one so that the timer window is visible to the speaker.

**Mode** - Choose an Operating mode (Manual, File-based or Automatic). The Operating Mode determines how the meeting items are sourced. In Manual mode, there are no meeting items and you have to specify the time of each item manually (using the "increment" and "decrement" buttons in the main window). In Automatic mode (the default), OnlyT chooses meeting items based on current date. In File-based mode you can specify an xml file named "talk_schedule.xml" containing the meeting items and store it in your "Documents\OnlyT" folder. A sample xml file is contained in the root of the OnlyT installation folder; you should modify it to suit your needs and copy it to your "Documents\OnlyT" folder. File-based mode is for advanced users.

**Automatic mode, Meeting** - When in automatic mode, OnlyT automatically selects either the midweek or weekend meeting based on the current date. However, you are free to manually choose the meeting from this dropdown list.

**Automatic mode, Circuit visit** - Check this box if it is the week of the circuit visit. OnlyT automatically adjusts the schedule of talks accordingly.

**Bell, Enabled** - Check this box to enable the automatic timer bell.

**Bell, Volume** - Adjust the volume of the timer bell. Note that the source of the bell audio is a file named "bell.mp3" - you can provide an alternative bell.mp3 file if you wish. Audio is sent to Windows default audio playback device.

**Always on top** - Check this box to allow OnlyT to remain on top of other application windows.
