Latency refers to a short period of delay (usually measured in milliseconds) between when an audio signal enters a system, and when it emerges. 

Voice changers and vocal processors like TAC/COM do introduce a small degree a latency, as they require a small buffer of samples during signal processing. Furthermore, VoIP programs such as Discord will also introduce a degree of latency during communication. However, there are measures can be taken to reduce latency.

## Isolating TAC/COM

If experiencing noticeable latency, it is first important to try and identify the program responsible. To isolate TAC/COM, set your input device to your desired microphone input, and your output device to your headset speakers.

Speak into the microphone, with and without the push-to-talk key enabled. Depending on your hardware, TAC/COM should not introduce more than ~30ms of latency. If there is a noticeable delay in your voice, then TAC/COM is responsible, and you should submit a bug report [here](https://github.com/Ozzletroll/TAC-COM/issues/new?assignees=&labels=bug&projects=&template=bug_report.md&title=%5BBUG%5D).

If there is no noticeable latency at this stage. Then TAC/COM is unlikely to be the source of the delay, and your chosen Virtual Audio Device is likely the cause.

## Adjusting Latency in Virtual Audio Devices

Virtual Audio Devices usually include a control panel or UI that lets you adjust their internal buffer. This is usually a trade-off between stability and responsiveness.

### VB-CABLE Virtual Audio Device

Installations of VB-CABLE also include a control panel, found in "Program Files/VB/CABLE", which also allows you to monitor input and output levels. You can adjust the latency value from the dropdown menu.

<p align="center">
  <img src="https://github.com/Ozzletroll/TAC-COM/blob/main/TAC_COM/Static/Images/vb-cable-latency.png" alt="Screenshot of VB-CABLE's Control Panel, with the latency menu highlighted.">
</p>

Setting the value lower will reduce the latency. However, setting the value too low can introduce errors and distortion, and at too low values will simply prevent audio playback.

Further support for VB-CABLE can be found [here](https://vb-audio.com/Services/support.htm), including excellent documentation, step-by-step youtube videos, and an extensive support Discord.

### VoiceMeeter

VoiceMeeter's UI includes the ability to easily adjust the internal buffer size. From the UI, right click the virtual input channel's samplerate/buffer label (this should read something like "48.0kHz - 7168 L"). Select your desired buffer size from the drop down menu.

<p align="center">
  <img src="https://github.com/Ozzletroll/TAC-COM/blob/main/TAC_COM/Static/Images/voicemeeter-latency.png" alt="Screenshot of VoiceMeeter's UI, with the buffer menu highlighted.">
</p>

Setting the value lower will reduce the latency. However, setting the value too low can introduce errors and distortion, and at too low values will simply prevent audio playback.

Further support for VoiceMeeter can be found [here](https://vb-audio.com/Services/support.htm), including excellent documentation, step-by-step youtube videos, and an extensive support Discord.