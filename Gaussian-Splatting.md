Gaussian Splatting is a new approach for creating photorealistic 3D scenes. Rather than constructing a traditional 3D model, as in photogrammetry, it focuses on representing scenes through image-based rendering, often producing more detailed and realistic results.

If you want to learn the basics, I recommend watching the following video: [How Gaussian Splatting is Changing 3D](https://www.youtube.com/watch?v=2Vx0pn9s1R4).

In order to use Gaussian Splatting in Unity, either use an asset to manage Gaussian Splats or install a free version. [Splatbridge-3d-gaussian-splatting]( https://assetstore.unity.com/packages/tools/utilities/splatbridge-3d-gaussian-splatting-import-stream-play-real-world--392164?srsltid=AYCX9vKOvXmJgtw9PPF1hIS-LQnXv3IM0Hqe6wdYKqpYv1xNXP-D_Hwr) is a paid asset with many options. Check the [videos](https://www.youtube.com/@straycats1797).

[UnityGaussianSplatting](https://github.com/aras-p/UnityGaussianSplatting) is a free asset that you can download from GitHub. It's easy: click on Code, then select Download ZIP. Once on your computer, open Unity and open the project GaussianExample-URP in UnityGaussianSplatting >> GaussianExample-URP.

You can open the project in Unity 6.3 (tested).

1. Scan an object or a place using Scaniverse [Scaniverse - iPhone](https://apps.apple.com/us/app/scaniverse-3d-scanner/id1541433223) or [Scaniverse - Android](https://play.google.com/store/apps/details?id=com.nianticlabs.scaniverse)

2. Export using PLY or SPZ format. Both work in Unity, but SPZ is much smaller (10 times). 

3. In Unity, open the GSTestScene scene.

4. To import your splat, go to tools >> Gaussian Splats >> Create GaussianSplatAsset

<p align="left"><img src="images/GaussianSplatAsset.jpg" width=50%></p>

5. In the assets, find the GaussianAsset folder and locate your scan (xxxxx scan). 

6. Go to the hierarchy and select GaussianSplats in the GSTestScene scene.

7. Drag your scan to the Asset in the Gaussian Splat Renderer.

Thanks to Aras Pranckevičius for the asset and [Cam Ayres](https://www.youtube.com/watch?v=BtHNZLrPuhs) for the excellent video explaining the procedure.

For virtual reality, also check [Constantin Kleinbeck](https://github.com/ninjamode/Unity-VR-Gaussian-Splatting)’s experiments based on UnityGaussianSplatting. I haven't tried it yet, but it adds virtual reality support and multi-layer rendering to allow more interaction with the splat. Here is a [video](https://www.youtube.com/watch?v=a6B9Ljci6iw) demonstrating his research. 

The following project demonstrates the use of the Insta360 camera and how to transfer your project into Unreal. I haven't tested it yet, but the workflow would be very similar to Unity. [Capture and Import Any Real Environments](https://www.youtube.com/watch?v=qrKhMgOlrF8)

To capture your splats and export them to SOG, many recommend [Supersplat](https://superspl.at)





