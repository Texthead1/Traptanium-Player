# Traptanium Player
No source code is available for this program due to overall code quality and management. This program is a rather haphazardly modified deprecated version of my in-progress tool Portal-To-Unity, and so the overall source code quality does not match to my standards. You can still quite easily view the decompiled C# code through the `Assembly-CSharp.dll` and a tool like [dnSpy](https://github.com/dnSpy/dnSpy).

## Download
Please head to the [releases](https://github.com/Texthead1/Traptanium-Player/releases) tab to download and run the program.

## Prerequisites
On Windows, the libusbK library must be used to detect Portals.

It can be installed via [Zadig](https://zadig.akeo.ie/) and appplied to any Portals you would like to interface with. If you are a user of the Dolphin Emulator and have used the Portals before, it's likely you already have the driver installed. You can change the driver of the Portal via Device Manager on Windows.

## Usage
![screenshot](/traptanium_player.png)

The application discovers `.wav` files in the directory of the executable `Traptanuim Player.exe`. Currently it will simply load the first `.wav` file it finds.

If needed, I may add the function to load other audio file formats or better file discovery in the future.

To load an audio clip, press the `Load .wav Audio` button in the bottom left of the screen. This will load an audio clip, if one can be found.

If a Traptanium Portal is plugged in, controls will show up on the right edge of the screen:
- Press the `Play AudioClip` button to start playing the loaded `.wav` file on the Portal.
  - The Portal expects 16-bit PCM, mono, 8000hz frequency audio data if it wants to play any sound. The program will automatically convert your audio into the correct format if needed after the `Play AudioClip` button is pressed for the first time.
- Press the `Start Audio Playback` button to begin an audio loopback, which will live convert and transfer your PC audio and play it on the Portal of Power. You can mute the audio device Windows is using to use the Portal as a pseudo-speaker for your device.
  - The button can be pressed again to cancel the audio playback.

While audio is playing, a seek bar will appear below the `Play AudioClip` button, which can be used to seek to different parts of the audio currently playing. There is currently no direct volume control slider.

## Notes
There is still leftover functionality for the program to read figures and show the names of Skylanders that are currently on the Portal - these won't harm the experience at all and the inclusion of these features can largely be ignored.
