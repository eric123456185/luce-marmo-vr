# 石与光 · 意式住宅全景

[进入全景](https://eric123456185.github.io/luce-marmo-vr/)

拖动环视，双指或滚轮缩放。点击房间标记或左下角「场景」切换空间。选择早晨、正午或傍晚后，可单独开关室内灯。右边的立方体打开全屋模型，眼睛图标可隐藏控件。

室内为基于 Blender 构图和光照的 AI 球面全景，窗外环境和日照均为模拟。全屋模型为轻量化展示版本。

使用 Three.js、qrcode-generator 和 Poly Haven 的 American Walnut Veneer、Hotel Rooftop Balcony 素材。
另使用 Poly Haven 的 Mid Century Lounge Chair、Modern Arm Chair 01、Throw Pillows 01、Rough Linen、Leather White 素材（CC0）。
新版软装加入 Poly Haven 的 Brown Leather 粗糙度贴图。客厅和餐厅可通过家具旁的加号转向家具并放大。
七个固定机位各有六种模拟光照。各视角的局部陈设可能存在差异，尺寸请以原始图纸为准。

高清版使用 Real-ESRGAN（Xintao Wang 等）进行全景纹理超分辨率处理。每个房间的 11 图像为底图，其他五张为光照系数图。请使用网页查看完整效果。

精细版在支持 WebGL 和足够纹理尺寸的设备上，按视角载入四个带重叠边缘的 WebP 分区，合计覆盖 7096 × 3548 像素。当前方向完成后显示「精细」，部分织物纹理为程序模拟。设备受限时回退到基础全景。

原图直载版使用 tour.html 进入。七个主视角另用独立 PNG 纹理，实时按相机朝向投射，并叠加光照。初始视角右侧「原图」可打开正午开灯的源图。其他方向使用分区全景，局部陈设和光照为模拟。
