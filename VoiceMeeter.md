VoiceMeeter is a free donationware virtual audio device made by VB-AUDIO, available [here](https://vb-audio.com/Voicemeeter/index.htm).

VoiceMeeter is a simple audio mixer with virtual audio devices used as Virtual I/O, to mix and manage any audio sources from or to any audio devices or applications.

## VoiceMeeter Installation:

1. Download and install VoiceMeeter following the instructions of the bundled installer.
2. Restart your PC to finalise the installation.
3. Check that your PC's default input and output devices have not defaulted to VoiceMeeter's virtual devices.

VB-Audio have more in-depth support available [here](https://vb-audio.com/Services/support.htm), including several youtube videos.

## TAC/COM Setup

1. Download the latest [release](https://github.com/Ozzletroll/TAC-COM/releases) (just the .zip file).
2. Extract the folder and run the TAC/COM executable.
3. Set the TAC/COM input device to your microphone input device.
4. Set the TAC/COM output device to "Voicemeeter Input (VB-Audio Voicemeeter VAIO)".

<p align="center">
  <img src="https://github.com/Ozzletroll/TAC-COM/blob/main/TAC_COM/Static/Images/setup-voicemeeter.png" alt="Screenshot of the TAC/COM window setup with a microphone input device and 'Voicemeeter Input (VB-Audio Voicemeeter VAIO)' as the output device.">
</p>

5. Open the VoiceMeeter application and wait for it to initialise.
6. Enable TAC/COM and speak into the mic. You should see VoiceMeeter's "VIRTUAL INPUT" and "VIRTUAL OUT B" meter levels react.

<p align="center">
  <img src="https://github.com/Ozzletroll/TAC-COM/blob/main/TAC_COM/Static/Images/voicemeeter.png" alt="Screenshot of VoiceMeeter's UI, with the VIRTUAL INPUT and VIRTUAL OUT B meters highlighted in red.">
</p>

## Discord Setup

1. Open Discord and navigate to "User Settings".
2. Under "App Settings", open "Voice & Video".
3. Set input device to "Voicemeeter Out B1 (VB-Audio Voicemeeter VAIO)".

<p align="center">
  <img src="https://github.com/Ozzletroll/TAC-COM/blob/main/TAC_COM/Static/Images/discord-setup-voicemeeter.png" alt="Screenshot of Discord's Voice & Video settings, with the input device set to 'Voicemeeter Out B1 (VB-Audio Voicemeeter VAIO)'.">
</p>

4. Turn off Discord's echo cancellation and set noise suppression to "None". Unless disabled, these settings will interfere with TAC/COM's radio mic sfx. TAC/COM uses it's own built-in adjustable noise gate that does not affect the sfx channel.

<p align="center">
  <img src="https://github.com/Ozzletroll/TAC-COM/blob/main/TAC_COM/Static/Images/discord-setup-2.png" alt="Screenshot of Discord's Voice & Video settings, with Noise Suppression set to 'None'.">
</p>

