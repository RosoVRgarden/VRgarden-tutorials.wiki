## General words

| Term | Meaning | 中文 |
|---|---|---|
| **optimisation** | Making a project run faster or use less memory | 最佳化 / 優化 |
| **performance** | How fast and smoothly the project runs | 效能 |
| **frame** | One image drawn on the screen | 幀 / 畫格 |
| **frame rate (fps)** | How many frames are drawn per second (VR needs 72–90 fps or more) | 幀率 / 每秒幀數 |
| **frame time (ms)** | How long one frame takes to draw, in milliseconds (11 ms = 90 fps) | 幀時間 |
| **CPU** | The main processor: runs the code and tells the GPU what to draw | 中央處理器 |
| **GPU** | The graphics processor: draws the triangles and pixels | 圖形處理器 / 顯示卡 |
| **bottleneck** | The part that slows everything down (CPU or GPU) | 瓶頸 |
| **memory / RAM** | Where the running program keeps its data | 記憶體 |
| **VRAM** | The graphics card's (GPU) own memory, for textures and meshes | 顯示記憶體 |
| **at runtime** | While the app is running (as opposed to in the Editor) | 執行時 / 運行時 |
| **real-time** | Calculated again every frame | 即時 |

## 1. Profiling

| Term | Meaning | 中文 |
|---|---|---|
| **profile / profiling** | Measuring what uses time and memory in your project | 效能分析 |
| **Profiler** | Unity's window for measuring CPU, GPU and memory use | 效能分析器 |
| **Stats window** | A quick overview of fps and draw calls in the Game view | 統計資訊視窗 |
| **Frame Debugger** | Shows, step by step, how Unity draws one frame | 幀除錯器 |

## 2. Culling

| Term | Meaning | 中文 |
|---|---|---|
| **culling** | Not drawing objects that can't be seen | 剔除 |
| **frustum** | The pyramid-shaped area the camera can see | 視錐 |
| **frustum culling** | Skipping objects outside the camera's view (automatic) | 視錐剔除 |
| **far plane** | The furthest distance the camera draws | 遠裁切面 |
| **occlusion culling** | Skipping objects hidden behind other objects | 遮擋剔除 |
| **occluder / occludee** | An object that hides others / an object that can be hidden | 遮擋物 / 被遮擋物 |
| **streaming** | Loading only the part of the world near the player | 串流載入 |

## 3. Level of detail

| Term | Meaning | 中文 |
|---|---|---|
| **LOD (level of detail)** | Simpler versions of a model, used when it is far away | 細節層次 |
| **poly / polygon count** | The number of triangles in a model | 多邊形數量 / 面數 |
| **impostor / billboard** | A flat picture that replaces a 3D object in the distance | 替身 / 看板 |
| **decimation** | Reducing the number of triangles in a mesh | 減面 |
| **normal map** | A texture that fakes surface detail without extra geometry | 法線貼圖 |

## 4. Batching

| Term | Meaning | 中文 |
|---|---|---|
| **draw call** | One instruction from the CPU to the GPU to draw something | 繪製呼叫 |
| **batching** | Grouping objects so they are drawn with fewer draw calls | 批次處理 / 合批 |
| **static batching** | Combining objects that don't move | 靜態合批 |
| **GPU instancing** | Drawing many copies of the same mesh in one go (trees, grass) | GPU 實例化 |
| **SRP Batcher** | URP's system for drawing objects with similar shaders faster | SRP 合批器 |
| **combining meshes** | Merging several objects into one mesh | 網格合併 |
| **texture atlas** | One big texture that holds the textures of many objects | 紋理圖集 |

## 5. Precomputation

| Term | Meaning | 中文 |
|---|---|---|
| **bake / baking** | Calculating something once in advance, instead of every frame | 烘焙 |
| **lightmap** | A texture that stores baked lighting and shadows | 光照貼圖 |
| **light probe** | A point that stores baked light for moving or small objects | 光照探針 |
| **reflection probe** | Captures the surroundings for reflections | 反射探針 |
| **global illumination (GI)** | Light that bounces from one surface to another | 全域照明 |
| **ambient occlusion (AO)** | Soft shadows in corners and where objects touch | 環境光遮蔽 |

## 6. Shading and pixels

| Term | Meaning | 中文 |
|---|---|---|
| **shader** | A small program that decides how a surface looks | 著色器 |
| **fill rate** | How many pixels the GPU can draw per second | 填充率 |
| **overdraw** | Drawing the same pixel several times (often with transparent objects) | 過度繪製 |
| **transparency / alpha blending** | See-through surfaces such as glass; expensive | 透明 / Alpha 混合 |
| **post-processing** | Effects added to the whole image at the end (bloom, depth of field) | 後製處理 |
| **anti-aliasing (MSAA)** | Smoothing jagged edges | 反鋸齒 |
| **render scale** | Drawing at a lower resolution to save GPU time | 渲染比例 |
| **foveated rendering** | Drawing the edges of the view at lower quality, where the eye sees less | 注視點渲染 |

## 7. Memory and data

| Term | Meaning | 中文 |
|---|---|---|
| **texture compression** | Making textures smaller in memory | 紋理壓縮 |
| **mipmaps** | Smaller copies of a texture used at a distance | 多級紋理 |
| **Addressables** | A system to load and unload assets only when needed | 可定址資源 |

## 8. CPU logic

| Term | Meaning | 中文 |
|---|---|---|
| **object pooling** | Reusing objects instead of creating and destroying them | 物件池 |
| **garbage collection (GC)** | Unity freeing unused memory; can cause short freezes | 垃圾回收 |
| **collider** | The invisible shape used for physics and collisions | 碰撞體 |
| **multithreading / Jobs** | Splitting work across several CPU cores | 多執行緒 |