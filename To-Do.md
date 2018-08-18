# Hardware Integration

* integrate LED changes into logo display code or vice versa
  * evaluate [PyDisplay](https://downloads.sourceforge.net/project/pydisplay/pydisplay-0.2/pydisplay-0.2.0/pydisplay-0.2.0.tar.gz?r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fpydisplay%2Ffiles%2Fpydisplay-0.2%2Fpydisplay-0.2.0%2Fpydisplay-0.2.0.tar.gz%2Fdownload&ts=1534530614) for using python for display connection
* create init script for displaying logo and disabling LEDs on boot
* disable the mycroft mark 1 platform service so it does not screw with things
* update arduino code for knobs to send media keys, to allow for easier testing using a regular keyboard.
* use the 'headless' mopidy plugin as a template for getting the knobs working to control mopidy

* Get a driver going for the ADC
* get a driver going for the FM radio
* get a driver going for the FM metadata
* write a mopidy plugin to scan the frequencies for stations, fill in metadata for channel names, and integrate FM radio in a similar way to internet radio.

* now that it's possible to use the radio without internet, add a battery
# Software integration
* decide on an architecture for the VFD. I *think* I will need to use a C++ app to get images to the screen fast enough to support low framerate video, then have it accept input (on a socket?) from multiple applications for displaying images and text. This could possibly use the LCDProc protocol.
* get PulseAudio spectrum analyser working with the VFD
* use PulseAudio array mic processing to enable using echo cancellation, since i can't use the echo cancellation built in to the mic. This should allow the speaker to hear me when music is playing.
* use PulseAudio to automatically decrease volume levels when mycroft detects speech (dings) or is speaking.
* remove that functionality from mycroft-mopidy-skill (it has too much latency anyway).
* make mopidy skill know about all plugins / album names / song titles (maybe with searching instead of pre-loading the info?)
* extend the mopidy headless frontend to display menus on the LCD and fully browse available media.