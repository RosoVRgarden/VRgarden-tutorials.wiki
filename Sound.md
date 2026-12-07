# VRgarden: Adding Sound

## Introduction

1. Create an Audio Mixer for your project (you only need one)</p>
Go to **Assets>Create>Audio Mixer**</p>

<p align="left"><img src="images/audio03.png"/></p>

2. Create a **GameObject>Create Empty**</p>
<p align="left"><img src="images/audio05.jpg"/></p>

3. Add a component to the GameObject: Audio Source</p>

<p align="left"><img src="images/audio01.png"/></p>

4. Import and choose your AudioClip, decide whether to **Play on Awake** (off if you trigger the sound through programming) and **Loop** the sound. Move **Spatial Blend** to 1 if you want the sound to be 3D. Then define the **distance** within which the volume is at its maximum: the min distance. The max distance is how far from the player the sound can be heard. The ratio of 1/500 suggested by Unity doesn't make much sense. In practice, it will look more like 5/10 for a sound that bleeds to the outside or even 10/11 if you want the sound to transition quickly. The **volume rolloff** allows you to see how the volume changes according to the listener (press play to see). Choose a linear change at the beginning (easy) but once you know what you want, you may want to change it to a logarithmic setting which is closer to reality.

<p align="left"><img src="images/audio04.png"/></p>

5. In the **Output** of the Audio Source, choose Master (that’s your Audio Mixer).</p>

<p align="left"><img src="images/audio02.png" width=50%></p>

## More

I have recently discovered one asset that solves the issues of audio sources: [[Sound Shapes]]. Create areas or attach to a mesh so the sound travels with the user for more precision.

There are other assets available that will allow you to work more precisely with space, such as [Audiobounce](https://assetstore.unity.com/packages/tools/audio/audiobounce-265785). See a [tutorial](https://www.youtube.com/watch?v=Avqa49j_FKQ).

## Sources and tutorials

Sounds: [freesound.org](https://freesound.org) and [sounddogs.com](https://sounddogs.com)

Further tutorials on [Audiosource](https://www.youtube.com/watch?v=QHfLHLemnk0) and [Audio Spatialization](https://www.youtube.com/watch?v=qzHpkGtcUM0)


