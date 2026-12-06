Unity [[Terrain]] and assistive assets such as [[Gaia-Pro]] or [[Microverse]] (preferred) are great ways to get you started with beautiful nature. Here, I'm examining other possibilities from ready-made nature to improving existing natural elements such as trees and grass. 

<p align="left"><img src="images/tve01.jpg" width=80%></p>

# Ready-Made Nature

In my opinion, the best and most up-to-date nature environments in Unity are from the company [NatureManufacture](https://naturemanufacture.com/assets/). We have a few available, such as Forest Environment, Ice World, L.V.E 2019 - Lava & Volcano Environment, Meadow Environment, Mountain Environment and River Valley to help you create quick scenarios in nature. With Microverse and the Biomes and Presets for MicroVerse, you can quickly adapt these terrains to your own requirements.

Unity also provides its own nature examples, such as [Book Of The Dead: Environment](https://assetstore.unity.com/packages/3d/environments/book-of-the-dead-environment-3d-sample-2023-121175?srsltid=AY6E960lGi45hZwSAosjfXwVSQOckfiGSyGqCH5htME5P1lNzAoZ-pgg) (HDRP only) and [Unity Terrain - URP Demo](https://assetstore.unity.com/packages/3d/environments/landscapes/unity-urp-terrain-terrain-sample-project-213197) that you can download for free from the asset store. There is another interesting one that you install from Unity Hub; it's part of the [Universal 3D sample](https://unity.com/demos/urp-3d-sample), and is called the Oasis. It's a simple scene in the desert from which you can learn best practices and which you can also use as an asset for a project. It also comes with a [tutorial](https://www.youtube.com/watch?v=lg1W3Deoprg) if you need a quick immersion into the possibilities offered by this asset.

<p align="left"><img src="images/tve03.jpg" width=80%></p>

# Elements of Nature

The elements of nature are the foliage (trees), grass, flowers, roots, trunk models, and ground textures. Trees, grass and flowers are either available as meshes (you can put them anywhere) or as terrain elements; beware of that difference. The Quixel library has many meshes (standalone objects), such as roots and trunk models, for added realism.

To get started, have a look at the packages from NatureManufacture:
- the Advanced Foliage Pack 2.0 (Foliage)
- the Advanced Rock Pack 2.0 (Rock)
- the Advanced Terrain Grass (Grass)

You can find good textures for nature in the **Ready-Made Nature** packages. They are also available in Landscape Ground Pack 2 or Landscape Ground Pack 3 if you need a smaller package.

You can find good trees in **Ready-Made Nature** packages but also in smaller packages like Tropical Forest Pack, Conifers (free) or the Animated Trees Package which includes a [tutorial](https://www.youtube.com/watch?v=GDQ9Vk1q1AI). If you are feeling adventurous, you can use the Broccoli Tree Creator using this [tutorial](https://www.youtube.com/watch?v=-2fN4E5tDNM).

# Better Nature: Shaders and Vertex Normals

If you are looking to implement movement in your foliage, I suggest using custom shaders. These are programs that run on the GPU (fast) and help you control the appearance of nature in a scene. To improve the look of nature, the most famous one is **The Visual Engine** (previously known as The Vegetation Engine) or TVE for short. The package is extremely well done with great examples (such as the Demo Diorama). There is a good [tutorial](https://www.youtube.com/watch?v=OlYMLqkocso&t=3s) to get you started. The main advantage of this tool is that you can take any asset, such as trees or grass, from other collections and change the shader so they can move with the wind and follow the seasons. It's extremely complete and a bit overwhelming in terms of possibilities. To change the shader to TVE, go to **Window > Boxophobic > The Visual Engine > Asset Converter**.

<p align="left"><img src="images/tve02.jpg" width=50%></p>

Another improvement can be done to trees and grass by renormalising their vertex normals. It's a little complex but makes a big difference to the appearance of trees which can then be used in The Visual Engine. From the package manager, download **Foliage Renormalizer**. It works out of the box in URP. 

1. Add the ‘Foliage Renormalizer Utility’ Component to your Foliage (use parent if separated)
2. Set your ‘Target Renderer’ to Leaves
3. Set your save paths.
4. Grass Mode Tickbox
5. If the foliage mesh is grass (or a similar small detail, like clovers), select grass mode and move on to the Grass Mode guide. Otherwise, leave unchecked and move on to the General Mode guide.
6. Grass mode: “Generate New Normals”
7. General mode: General mode has 2 steps: Generating the proxy mesh, and then Generating the Output Mesh.
8. You can then optionally view the generated proxy mesh by clicking “Show Proxy Mesh”
9. Generating the output mesh
10. You can optionally revert back to your original mesh/normals with the “Restore Original Mesh” button.

# More
[Speedtree](https://unity.com/products/speedtree) is one of the best tools to make trees. You can use it for free, but you need to pay a license fee (USD 19) if you want to export your tree to Unity. Here is a [tutorial](https://www.youtube.com/watch?v=hI7lQq4m_J8) that shows how a professional studio uses this tool.
