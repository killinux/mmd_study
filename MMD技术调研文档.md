# MMD 生态技术调研文档

> 调研日期：2026-05-29
> 涵盖范围：MMD 核心原理、PMX 格式规范、PMX Editor 工作原理、Blender 插件 mmd_tools 原理、模型转换行业方案对比

---

## 目录

- [一、MikuMikuDance (MMD) 核心原理](#一mikumikudance-mmd-核心原理)
  - [1.1 概述与历史](#11-概述与历史)
  - [1.2 渲染架构](#12-渲染架构)
  - [1.3 文件格式体系](#13-文件格式体系)
  - [1.4 骨骼动画与 IK 系统](#14-骨骼动画与-ik-系统)
  - [1.5 表情变形 (Morph) 系统](#15-表情变形-morph-系统)
  - [1.6 物理引擎 (Bullet Physics)](#16-物理引擎-bullet-physics)
  - [1.7 卡通渲染 (Toon Shading)](#17-卡通渲染-toon-shading)
  - [1.8 MikuMikuEffect (MME)](#18-mikumikueffect-mme)
- [二、PMX 文件格式规范](#二pmx-文件格式规范)
  - [2.1 PMD 与 PMX 的区别](#21-pmd-与-pmx-的区别)
  - [2.2 PMX 文件结构详解](#22-pmx-文件结构详解)
  - [2.3 VMD 动作格式](#23-vmd-动作格式)
  - [2.4 其他格式](#24-其他格式)
- [三、PMX Editor 工作原理](#三pmx-editor-工作原理)
  - [3.1 概述](#31-概述)
  - [3.2 技术栈](#32-技术栈)
  - [3.3 核心功能模块](#33-核心功能模块)
  - [3.4 插件系统](#34-插件系统)
- [四、Blender 插件 mmd_tools 原理](#四blender-插件-mmd_tools-原理)
  - [4.1 概述与维护历史](#41-概述与维护历史)
  - [4.2 PMX 导入管线](#42-pmx-导入管线)
  - [4.3 PMX 导出管线](#43-pmx-导出管线)
  - [4.4 VMD 动作导入导出](#44-vmd-动作导入导出)
  - [4.5 核心技术挑战](#45-核心技术挑战)
  - [4.6 插件代码架构](#46-插件代码架构)
  - [4.7 已知局限性](#47-已知局限性)
- [五、模型转换为 MMD 的行业方案](#五模型转换为-mmd-的行业方案)
  - [5.1 直接转换工具](#51-直接转换工具)
  - [5.2 按源格式分类的方案](#52-按源格式分类的方案)
  - [5.3 自动化/半自动化工具](#53-自动化半自动化工具)
  - [5.4 转换核心挑战](#54-转换核心挑战)
  - [5.5 方案质量对比表](#55-方案质量对比表)
  - [5.6 推荐工作流](#56-推荐工作流)

---

## 一、MikuMikuDance (MMD) 核心原理

### 1.1 概述与历史

**MikuMikuDance (MMD)** 是一款免费的 3D 动画制作软件，最初用于制作 Vocaloid 角色（尤其是初音未来）的舞蹈视频。使用 C++ 编写，仅运行于 Microsoft Windows。

**开发者：** 樋口優（HiguchiM / 樋口M），日本 Nico Nico 动画平台上的 3D 程序开发者。2007 年 10 月初音未来发布后，他认为当时的 3D 软件过于复杂，因此创建了这款极简的 3D 动画工具。

**版本时间线：**

| 时间 | 事件 |
|------|------|
| 2008-02-24 | MMD 首次发布 |
| 2010-05-25 (v4.03) | 加入英语语言模式 |
| 2011-05-26 | 宣布停止开发 |
| 2013-06-01 | 意外回归，发布 v7.39m |
| 2019-12-10 (v9.32) | 最终版本，含 32 位和 64 位版本 |
| 至今 | 未再更新，源代码从未公开 |

MMD 在约 5 年内成为日本第一大动画软件，产生了超过 10 万个用户生成的 MMD 视频。

### 1.2 渲染架构

MMD 基于 **DirectX 9**（需要 d3dx9 运行时库），使用 DirectX 9 固定功能管线和可编程着色器管线进行渲染。

**渲染流程（多 Pass）：**

```
┌─────────────────────────────────────────────────────────┐
│  Pass 1: zplot (深度绘制)                                │
│  → 从光源视角渲染场景深度到阴影缓冲区                     │
│  → 顶点经 LightWorldViewProjMatrix 变换                  │
├─────────────────────────────────────────────────────────┤
│  Pass 2: shadow (地面阴影)                               │
│  → 将模型投影到地面平面，绘制简单的平面阴影                │
├─────────────────────────────────────────────────────────┤
│  Pass 3: edge (描边)                                     │
│  → 沿法线方向膨胀顶点，绘制黑色轮廓线                     │
│  → 描边颜色、粗细、透明度可按材质配置                     │
├─────────────────────────────────────────────────────────┤
│  Pass 4: object (物体渲染，无自阴影)                      │
│  → 应用漫反射、环境光、高光、Toon 光照                    │
├─────────────────────────────────────────────────────────┤
│  Pass 5: object_ss (物体渲染，含自阴影)                   │
│  → 比较顶点深度与阴影缓冲区                              │
│  → 在基础颜色与自阴影颜色之间线性插值                     │
└─────────────────────────────────────────────────────────┘
```

**着色器规格：** Vertex Shader 2.0 (`vs_2_0`)，Pixel Shader 3.0 (`ps_3_0`)

**着色器可用变量：**
- 变换矩阵：WorldViewProjMatrix, LightWorldViewProjMatrix, ViewMatrix, WorldMatrix
- 光照数据：LightDirection, LightDiffuse, LightAmbient
- 相机位置
- 材质属性：漫反射/环境光/自发光/高光颜色、Toon 颜色、描边颜色

### 1.3 文件格式体系

MMD 生态使用以下文件格式：

| 格式 | 用途 | 编码 | 类型 |
|------|------|------|------|
| **PMD** | 旧版模型格式 (Polygon Model Data) | 二进制, Shift-JIS | 模型 |
| **PMX** | 新版模型格式 (Polygon Model eXtended) | 二进制, UTF-16LE/UTF-8 | 模型 |
| **VMD** | 动作数据 (Vocaloid Motion Data) | 二进制, Shift-JIS | 动画 |
| **VPD** | 姿势数据 (Vocaloid Pose Data) | 纯文本, Shift-JIS | 单帧姿势 |
| **VSQ** | 序列数据 (Vocaloid Sequence) | - | 口型同步 |
| **.X** | DirectX 模型文件 | - | 配件/舞台 |
| **.PMM** | 项目文件 | - | 场景引用 |
| **.SPH/.SPA** | 球面贴图 (乘法/加法) | - | 材质效果 |
| **.WAV** | 唯一支持的音频格式 | - | 音频 |

### 1.4 骨骼动画与 IK 系统

**正向运动学 (FK)：** 标准层级骨骼变换，父骨骼的变换沿层级向下传播。大部分身体动画使用 FK。

**逆向运动学 (IK)：** MMD 使用 **四元数循环坐标下降法 (Quaternion CCD)** 算法：
- 从 IK 链末端向根部迭代调整每个关节
- 最小化末端执行器与目标位置之间的距离
- 主要应用：腿部 IK（脚固定在地面）、脚趾 IK

**IK 配置参数（每条链）：**
- 目标骨骼索引
- 迭代次数 (loop count)
- 限制角度 (limit radian)
- 链接骨骼列表（可含每骨骼角度限制）

**骨骼变形层级：** 骨骼有变形层 (tier) 值（通常为 0）。MMD 按层级分多趟处理——先处理所有 tier-0 骨骼（按列表顺序），然后 tier-1，以此类推。"物理后" (after physics) 标志使骨骼在物理模拟后再处理。

**标准骨架：** 几乎所有 MMD 模型遵循标准化人形骨架。这种标准化使得动作数据 (.vmd) 可以在不同模型之间共享——这是 MMD 生态的关键设计决策。

### 1.5 表情变形 (Morph) 系统

PMX 支持的变形类型：

| 类型 | 说明 | 典型用途 |
|------|------|----------|
| **顶点变形** | 直接修改顶点位置（位移向量） | 面部表情：微笑、眨眼、口型 |
| **骨骼变形** | 同时平移/旋转多个骨骼 | 复杂姿态调整 |
| **UV 变形** | 移动纹理坐标 | 纹理滚动、区域切换 |
| **材质变形** | 改变材质属性（颜色、透明度等） | 脸红、部件透明化 |
| **组合变形** | 打包多个变形到单个滑块 | 复合表情 |
| **翻转变形** (2.1) | 变形状态二值切换 | - |
| **冲击变形** (2.1) | 对刚体施加物理冲击 | - |

变形权重范围 0.0~1.0，多个变形可同时激活并以加法混合。VMD 中通过关键帧存储变形权重，帧间线性插值。

### 1.6 物理引擎 (Bullet Physics)

MMD 集成 **Bullet Physics** 引擎（原版 MMD 使用 v2.75）。

**刚体系统：**

三种动力学模式：

| 模式 | 说明 | 用途 |
|------|------|------|
| **跟随骨骼 (Kinematic/Static)** | 骨骼控制刚体位置，不受物理影响 | 躯干核心骨骼（胸部、头部、上臂） |
| **物理演算 (Dynamic)** | 物理引擎控制刚体→控制骨骼 | 自由摆动元素（发梢、裙边、吊饰） |
| **物理+骨骼 (Dynamic+Bone)** | 混合模式，骨骼和物理共同决定 | 过渡性元素 |

**碰撞形状：** 球体、盒体、胶囊体

**碰撞组系统：** 16 组碰撞组，使用布尔掩码向量控制。允许模型不同部分间的选择性碰撞（如头发不自碰但与身体碰撞）。

**关节/约束系统：**

| 关节类型 | 说明 | 用途 |
|----------|------|------|
| **Spring 6DOF** | 6 自由度 + 弹簧常数 | 头发/衣服链（最常用） |
| **6DOF** | 6 自由度，无弹簧 | 一般约束 |
| **P2P** | 球窝关节 | 球关节连接 |
| **ConeTwist** | 锥形扭曲约束 | 肩部关节 |
| **Slider** | 线性滑动 | 滑动机构 |
| **Hinge** | 单轴旋转 | 铰链结构 |

**头发物理链示例：**

```
头骨骼 (Kinematic)
  ├── 刚体1 (Capsule) ──关节(Spring6DOF)──→ 刚体2 (Dynamic, Capsule)
  │                                           ──关节──→ 刚体3 (Dynamic)
  │                                                       ──关节──→ 刚体4 (Dynamic)
  └── 每个刚体参数：质量、弹簧刚度、阻尼、角度限制
```

**模拟顺序：**
1. 计算所有 tier-0 骨骼
2. 计算 tier-1, tier-2... 骨骼
3. 运行物理模拟
4. 处理"物理后"骨骼（使用物理确定的朝向）

### 1.7 卡通渲染 (Toon Shading)

MMD 的标志性动漫渲染风格通过以下系统协同实现：

**Toon 纹理：** 1D 渐变纹理（内置 toon01.bmp~toon10.bmp），将表面法线与光线方向的点积映射到颜色。Toon 纹理左侧是亮部颜色，右侧是阴影颜色，中间的过渡控制光影分界。

**材质光照模型：**
```
最终颜色 = (纹理 × 环境光) + (纹理 × 漫反射) + 高光
```
- 环境光代表阴影/暗部颜色
- 高光不受纹理颜色调制（直接叠加）
- "Reflect" 值通过指数运算控制高光大小

**球面贴图：**
- `.sph`（乘法球面贴图）：创建虹彩/环境反射效果
- `.spa`（加法球面贴图）：添加视角相关高光，模拟方向光反射

**描边/轮廓渲染：** 专用描边 Pass 沿法线膨胀顶点以创建黑色轮廓。可按材质配置描边颜色、粗细和透明度。每顶点的描边缩放允许精细控制。

**自阴影系统：** 使用阴影映射（深度缓冲区比较），两种模式（SKII1/SKII2）控制阴影质量和屏幕空间衰减校正。

### 1.8 MikuMikuEffect (MME)

MME 是 MMD 的插件，通过 HLSL 着色器极大扩展渲染能力：

**两类效果：**
1. **.x 配件效果** — 环境/后处理（扩散、SSAO、高斯模糊、泛光、景深、粒子效果）
2. **.fx 模型效果** — 按模型应用（Toon 着色器、PBR 着色器、次表面散射）

**著名效果包：**
- **Ray-MMD** — 基于物理的渲染 (PBR) 着色器，提供逼真光照和反射

### 1.9 技术局限性

| 类别 | 局限 |
|------|------|
| 平台 | 仅 Windows，DirectX 9，无 macOS/Linux 支持 |
| 渲染 | 锁定 DX9，无原生 PBR，固定 10 套内置 Toon 纹理 |
| 模型 | PMD 顶点索引 16 位（最大 65535），单顶点最多 4 骨骼影响 |
| 动画 | 纯关键帧，无程序化动画，IK 仅 CCD 算法 |
| 兼容性 | VMD 骨骼名限 15 字节 (Shift-JIS)，超长名静默截断 |
| 开发 | 源代码从未公开，2019 年停止更新 |

---

## 二、PMX 文件格式规范

### 2.1 PMD 与 PMX 的区别

| 特性 | PMD (旧) | PMX (新) |
|------|----------|----------|
| **文本编码** | 仅 Shift-JIS | UTF-16LE 或 UTF-8 可选 |
| **索引大小** | 固定 | 可变 (1/2/4 字节) |
| **骨骼系统** | 10 种固定骨骼类型 | 5 种可配置属性自由组合 |
| **材质名称** | 仅通用 "material#" | 自定义名称 |
| **材质变形** | 不支持 | 完整材质属性动画 |
| **骨骼变形** | 不支持 | 多骨骼预设运动 |
| **UV 变形** | 不支持 | UV 坐标动画 |
| **追加变换** | 不支持 | 骨骼继承（旋转/平移+影响度） |
| **变形顺序** | 隐式 | 显式可配置层级 |
| **阴影控制** | 有限 | 按材质指定 |
| **软体** | 不支持 | v2.1 支持 |
| **顶点色** | 不支持 | v2.1 支持 |
| **关节类型** | 仅 Spring 6DOF | +6DOF, P2P, ConeTwist, Slider, Hinge (v2.1) |
| **变形方式** | BDEF1/2/4, SDEF | +QDEF (v2.1) |

PMX 与 PMD 完全不兼容。许多工具在加载时内部将 PMD 转换为 PMX 以统一处理。

### 2.2 PMX 文件结构详解

PMX 为小端序 (little-endian) 二进制格式。**必须以二进制模式读取**，因为数据中可能合法出现 EOF 标记 (0x1A)。

#### 基本数据类型

| 类型 | 大小 | 说明 |
|------|------|------|
| byte/ubyte | 1B | 有符号/无符号 8 位整数 |
| short/ushort | 2B | 有符号/无符号 16 位整数 |
| int/uint | 4B | 有符号/无符号 32 位整数 |
| float | 4B | IEEE 754 单精度浮点 |
| vec2/vec3/vec4 | 8/12/16B | 2/3/4 个 float |
| text | 可变 | 4 字节长度前缀 + 字节数据 |
| index | 1/2/4B | 可变大小引用（由全局头决定） |

#### 完整文件结构（11 个区段，按顺序排列）

```
╔═══════════════════════════════════════════════════════════╗
║  1. HEADER（文件头）                                       ║
╠═══════════════════════════════════════════════════════════╣
║  签名: "PMX " (4字节, 0x50 0x4D 0x58 0x20)               ║
║  版本: float (2.0 或 2.1)                                 ║
║  全局参数数量: 1字节 (v2.0 固定为 8)                       ║
║  全局参数 (8字节):                                        ║
║    [0] 文本编码: 0=UTF-16LE, 1=UTF-8                     ║
║    [1] 附加 vec4 数量: 0~4                                ║
║    [2] 顶点索引大小: 1/2/4 字节                           ║
║    [3] 纹理索引大小: 1/2/4 字节                           ║
║    [4] 材质索引大小: 1/2/4 字节                           ║
║    [5] 骨骼索引大小: 1/2/4 字节                           ║
║    [6] 变形索引大小: 1/2/4 字节                           ║
║    [7] 刚体索引大小: 1/2/4 字节                           ║
║  模型名称 (日文/英文): text × 2                           ║
║  注释 (日文/英文): text × 2                               ║
╠═══════════════════════════════════════════════════════════╣
║  2. VERTEX DATA（顶点数据）                               ║
╠═══════════════════════════════════════════════════════════╣
║  顶点数: int                                              ║
║  每个顶点:                                                ║
║    位置: vec3                                             ║
║    法线: vec3                                             ║
║    UV: vec2                                               ║
║    附加 vec4: 0~4 个                                      ║
║    权重变形类型: byte                                      ║
║      0=BDEF1 (单骨骼, 权重1.0)                            ║
║      1=BDEF2 (两骨骼, 一个权重值)                          ║
║      2=BDEF4 (四骨骼, 四个权重, 可能不归一化)              ║
║      3=SDEF  (球面变形, 两骨骼 + C/R0/R1 向量)            ║
║      4=QDEF  (四元数变形, 仅v2.1, MMD不支持)              ║
║    描边缩放: float                                        ║
╠═══════════════════════════════════════════════════════════╣
║  3. SURFACE DATA（面数据）                                ║
╠═══════════════════════════════════════════════════════════╣
║  面数: int (必须被3整除)                                   ║
║  每3个顶点索引构成一个三角形, 顺时针缠绕                    ║
╠═══════════════════════════════════════════════════════════╣
║  4. TEXTURE DATA（纹理数据）                              ║
╠═══════════════════════════════════════════════════════════╣
║  纹理数: int                                              ║
║  每个纹理: 文件路径 (text)                                 ║
║  支持: BMP, PNG, TGA, JPG, DDS                            ║
║  内置 Toon: toon01.bmp ~ toon10.bmp                      ║
╠═══════════════════════════════════════════════════════════╣
║  5. MATERIAL DATA（材质数据）                             ║
╠═══════════════════════════════════════════════════════════╣
║  材质数: int                                              ║
║  每个材质:                                                ║
║    名称 (日/英): text × 2                                 ║
║    漫反射: vec4 (RGBA, alpha控制透明度)                    ║
║    高光: vec3 + 高光强度: float                            ║
║    环境光: vec3                                           ║
║    绘制标志 (16位):                                       ║
║      bit0=双面 bit1=地面阴影 bit2=投射阴影                 ║
║      bit3=接收阴影 bit4=描边 bit5=顶点色(v2.1)            ║
║      bit6=点绘制(v2.1) bit7=线绘制(v2.1)                  ║
║    描边颜色: vec4 + 描边大小: float                        ║
║    纹理索引, 环境贴图索引: index                           ║
║    环境混合模式: 0=禁用 1=乘法 2=加法 3=附加vec4           ║
║    Toon 引用: 0=自定义纹理 1=内置(0~9)                    ║
║    元数据: text                                           ║
║    面数: int (该材质使用的三角面数)                         ║
╠═══════════════════════════════════════════════════════════╣
║  6. BONE DATA（骨骼数据）                                 ║
╠═══════════════════════════════════════════════════════════╣
║  骨骼数: int                                              ║
║  每个骨骼:                                                ║
║    名称 (日/英): text × 2                                 ║
║    位置: vec3                                             ║
║    父骨骼索引: index (-1=根)                              ║
║    变形层: int (越小越先处理)                               ║
║    标志 (16位):                                           ║
║      bit0=索引尾 bit1=可旋转 bit2=可平移                   ║
║      bit3=可见 bit4=启用 bit5=IK                          ║
║      bit8=继承旋转 bit9=继承平移 bit10=固定轴              ║
║      bit11=局部坐标 bit12=物理后变形 bit13=外部父变形       ║
║    尾部位置: vec3 或 骨骼索引                               ║
║    条件数据: 继承/固定轴/局部坐标/外部父/IK                 ║
║    IK 数据 (若启用):                                      ║
║      目标骨骼, 迭代次数, 限制角度                          ║
║      链接骨骼数组 (每个含骨骼索引+可选角度限制)             ║
╠═══════════════════════════════════════════════════════════╣
║  7. MORPH DATA（变形数据）                                ║
╠═══════════════════════════════════════════════════════════╣
║  变形数: int                                              ║
║  每个变形:                                                ║
║    名称 (日/英): text × 2                                 ║
║    面板类型: byte (0=隐藏 1=眉毛 2=眼睛 3=嘴巴 4=其他)    ║
║    变形类型: byte (0~10, 详见下方)                         ║
║    偏移数: int                                            ║
║    偏移数据 (结构因类型而异)                                ║
║  类型列表:                                                ║
║    0=组合 1=顶点 2=骨骼 3=UV 4~7=UV扩展                   ║
║    8=材质 9=翻转(v2.1) 10=冲击(v2.1)                      ║
╠═══════════════════════════════════════════════════════════╣
║  8. DISPLAY FRAME DATA（显示枠数据）                      ║
╠═══════════════════════════════════════════════════════════╣
║  显示枠数: int                                            ║
║  每个显示枠:                                              ║
║    名称 (日/英): text × 2                                 ║
║    特殊标志: byte                                         ║
║    帧数: int                                              ║
║    帧条目: 类型(0=骨骼/1=变形) + 对应索引                  ║
╠═══════════════════════════════════════════════════════════╣
║  9. RIGID BODY DATA（刚体数据）                           ║
╠═══════════════════════════════════════════════════════════╣
║  刚体数: int                                              ║
║  每个刚体:                                                ║
║    名称 (日/英): text × 2                                 ║
║    关联骨骼索引                                           ║
║    碰撞组 ID: byte (0~15)                                 ║
║    非碰撞组掩码: short (16位)                              ║
║    形状: byte (0=球 1=盒 2=胶囊)                          ║
║    大小: vec3, 位置: vec3, 旋转: vec3                     ║
║    质量, 移动衰减, 旋转衰减, 弹力, 摩擦: float × 5       ║
║    物理模式: byte (0=跟随 1=物理 2=物理+骨骼)             ║
╠═══════════════════════════════════════════════════════════╣
║  10. JOINT DATA（关节数据）                               ║
╠═══════════════════════════════════════════════════════════╣
║  关节数: int                                              ║
║  每个关节:                                                ║
║    名称 (日/英): text × 2                                 ║
║    类型: byte (0~5, Spring6DOF/6DOF/P2P/ConeTwist等)     ║
║    刚体A索引, 刚体B索引                                   ║
║    位置: vec3, 旋转: vec3                                 ║
║    位置限制(最小/最大): vec3 × 2                           ║
║    旋转限制(最小/最大): vec3 × 2                           ║
║    位置弹簧常数: vec3                                     ║
║    旋转弹簧常数: vec3                                     ║
╠═══════════════════════════════════════════════════════════╣
║  11. SOFT BODY DATA（软体数据, 仅 v2.1）                  ║
╠═══════════════════════════════════════════════════════════╣
║  软体数: int                                              ║
║  每个软体:                                                ║
║    名称, 形状类型(0=TriMesh/1=Rope), 材质索引             ║
║    碰撞组, 标志, 物理参数, 气动力学模型                    ║
║    13个配置系数, 8个簇参数, 4个迭代次数                     ║
║    3个材质刚度系数, 锚点数组, 顶点钉固数组                  ║
╚═══════════════════════════════════════════════════════════╝
```

### 2.3 VMD 动作格式

VMD (Vocaloid Motion Data) 是小端序二进制文件，使用 Shift-JIS 编码文本。

**文件头：**
- 签名 (30字节): `"Vocaloid Motion Data 0002"` (v2)
- 模型名 (20字节): Shift-JIS 编码

**数据区段（固定顺序）：**

**骨骼关键帧（每帧 111 字节）：**
```
骨骼名:     15字节 (Shift-JIS, 超长截断)
帧号:       uint32
位置:       float32 × 3 (X, Y, Z)
旋转:       float32 × 4 (四元数 X, Y, Z, W)
插值曲线:   64字节
```

**64 字节插值结构**编码了 4 条独立的三次贝塞尔曲线（X位移、Y位移、Z位移、旋转），每条曲线由 128×128 网格上的两个控制点定义（值范围 0~127）。

**变形关键帧（每帧 23 字节）：**
```
变形名:     15字节 (Shift-JIS)
帧号:       uint32
权重:       float32 (0.0 ~ 1.0)
```

**相机关键帧：**
```
帧号, 距离(轨道半径), 位置(vec3), 旋转(vec3),
插值(24字节, 6条贝塞尔曲线), 视场角(uint32), 投影类型(byte)
```

**光照/自阴影/属性关键帧：** 分别存储颜色方向、阴影参数、模型可见性和 IK 开关。

### 2.4 其他格式

- **VPD (Vocaloid Pose Data):** 纯文本文件，存储单帧姿势（骨骼变换 + 变形权重），Shift-JIS 编码
- **DirectX .X 文件:** 配件和舞台的标准格式，通过配件面板加载
- **.PMM 项目文件:** 存储场景中所有元素的引用

---

## 三、PMX Editor 工作原理

### 3.1 概述

**PMX Editor** (PmxEditor, PMXエディタ) 是 MMD 生态中分析、创建和编辑 3D 模型数据的核心专业工具。免费软件，由日本开发者 **極北P (KyokuhokuP)** 创建。

**版本历史：**
- 前身为 **PMD Editor**（处理旧版 PMD 格式，已停产）
- 当前主版本：**v0273** (2022-07-25)
- 最新版本：**v0275** (2023-03-05，引入开发环境变更，有部分 bug)
- 下载地址：`kkhk22.seesaa.net`（仅日本 IP 可访问）
- 社区英文翻译由 johnwithlenon、Inochi-PM 等维护

**系统要求：**
- Windows XP+，推荐 Windows 10 64 位
- 需要 Shader Model 3.0+ 显卡
- 依赖：.NET Framework 4.0, DirectX 9 运行时, VC++ 2010/2013 Redistributable

### 3.2 技术栈

```
┌─────────────────────────────────────────┐
│          PMX Editor 技术栈               │
├─────────────────────────────────────────┤
│  UI 层      │  Windows .NET Framework   │
│  3D 渲染    │  DirectX 9.0c → SlimDX    │
│  物理模拟   │  Bullet Physics            │
│  插件系统   │  C# .NET 程序集 (DLL)      │
│  平台       │  PmxEditor.exe (32位)      │
│             │  PmxEditor_x64.exe (64位)  │
└─────────────────────────────────────────┘
```

**文件 I/O：** PMX Editor 以二进制流方式读取 PMX 文件，按全局头中指定的编码和索引大小逐段解析 11 个区段。也可读写 PMD 和 .X 格式，执行内部转换。

### 3.3 核心功能模块

#### 3D 模型视图 (PmxView)

基于 SlimDX/DirectX 的 3D 视口，支持：
- 顶点、面、骨骼、刚体、关节的 3D 空间直接选择
- 多种选择模式（单个、矩形、套索）
- 对象编辑（移动、旋转、缩放）
- **权重绘制** (F6)：三种模式——圆形填充、圆形渐变、线性渐变
  - 颜色可视化：红=高权重, 蓝=低权重, 黑灰=无权重
  - 自动权重归一化
  - 材质/骨骼遮罩 (F3) 限制绘制范围

#### 标签数据面板

列表式编辑界面，按 PMX 格式区段组织标签页：
- 信息、顶点、面、材质、骨骼、变形、显示枠、刚体、关节、软体
- 支持直接数值编辑、按索引/名称导航、多选操作

#### TransformView 变换视图 (F9)

编辑器内的迷你 MMD 测试环境：
- 骨骼拖拽操控和直接数值输入
- 变形滑块测试表情
- 物理模拟开关（启用/禁用重力，运行 Bullet 物理）
- VMD 动作文件回放（30/60 FPS）
- VPD 姿势加载/保存
- 状态传输到运行中的 MMD 实例
- 将变形结果烘焙回基础形状

#### 数据交换

- CSV 导入/导出（材质、骨骼、变形、显示枠），支持表格软件批量编辑
- 向量复制/粘贴
- 剪贴板集成

### 3.4 插件系统

- 插件为 C# DLL 程序集，放置在 `_plugin\User\` 子目录
- 引用 `PEPlugin.dll`（核心 API）和可选的 `SlimDX.dll`
- 目标：.NET Framework 4.7.2/4.8, C# 7.3 以下, x86 (32位)
- 入口：实现 `IPEPlugin` 接口，提供 `Name`, `Version`, `Description` 属性和 `Run(IPERunArgs)` 方法
- 核心 API 接口：`IPXPmx`（完整模型）, `IPXPmxBuilder`（元素工厂）, `IPXBone`, `IPXMorph`, `IPXMaterial` 等

**常用插件：**

| 插件 | 功能 |
|------|------|
| **IKMakerX** | 自动创建手臂 IK 骨骼 |
| **LegToe IK Generator** | 自动创建腿/脚趾 IK 骨骼 |
| **ArmIKPlus** | 为手臂添加类似腿部的 IK 结构 |

---

## 四、Blender 插件 mmd_tools 原理

### 4.1 概述与维护历史

**mmd_tools** 是一个开源 Blender 插件，纯 Python 编写，GPLv3 许可证。实现 MMD 资产的双向导入/导出。

**维护历史经历三个阶段：**

| 阶段 | 维护者 | 仓库 | 状态 |
|------|--------|------|------|
| 第一代 | sugiany | github.com/sugiany/blender_mmd_tools | 原始创建者，长期不活跃 |
| 第二代 | powroupi | github.com/powroupi/blender_mmd_tools | 重大扩展，2022年5月停止维护 |
| 第三代 | UuuNyaa / MMD-Blender | **github.com/MMD-Blender/blender_mmd_tools** | **当前活跃** |

**当前版本：** v4.5.11 (2026年5月)，3100+ stars，支持 Blender 4.2 LTS ~ 5.1。也上架了 Blender Extensions 官方平台。

### 4.2 PMX 导入管线

入口为 `ImportPmx` 算子 (`mmd_tools/operators/fileio.py`)。PMD 文件先内部转换为 PMX 格式再统一处理。核心类为 `PMXImporter` (`mmd_tools/core/pmx/importer.py`)。

#### 坐标系转换

这是最核心的技术挑战。

```
MMD:     左手坐标系, Y 轴向上
Blender: 右手坐标系, Z 轴向上

转换矩阵 (TO_PMX_MATRIX):
┌ 1  0  0  0 ┐
│ 0  0  1  0 │    → Y 轴和 Z 轴互换
│ 0  1  0  0 │
└ 0  0  0  1 ┘

UV 坐标: V 分量翻转 (flipUV_V)
缩放: 内部比例 = 1.0 / scale (默认 scale=0.2, 即乘 5.0)
```

#### Blender 中的模型层级

```
Root Empty (根空物体)
├── mmd_root 自定义属性 (模型名, 缩放, 显示枠, 变形定义)
├── Armature Object (骨架)  [modelname]_arm
│   └── 所有骨骼
├── Mesh Object(s) (网格)
│   └── 几何体, 材质, Shape Keys
├── Rigid Body Collection (刚体集合)
│   └── 刚体对象
└── Joint Collection (关节集合)
    └── 关节对象
```

#### 骨骼转换

`__importBones()` 重建完整的骨骼层级：

| PMX 概念 | Blender 映射 | 说明 |
|----------|-------------|------|
| 骨骼位置 | EditBone 位置 | Y/Z 轴互换 |
| 父子关系 | Blender 原生骨骼父子 | 直接映射 |
| 骨骼尾部 | 计算生成 | PMX 骨骼仅有点位置，Blender 骨骼是线段(头+尾) |
| IK 链 | Blender IK 约束 | 通过 fix_IK_links 选项调整 |
| 追加变换 | 专用骨骼约束 | 旋转/平移继承 |
| 固定轴/局部轴 | 自定义骨骼属性 | 存储 MMD 局部坐标系 |
| IK 目标 | Shadow bones (影子骨骼) | 桥接 MMD 和 Blender IK 系统的结构差异 |

**已知问题：** 导入的骨骼局部轴与 Blender 的 X 镜像编辑模式不兼容。

#### 变形 (Morph) 转换

| MMD 变形类型 | Blender 映射 | 可否在 Blender 中动画 |
|-------------|-------------|---------------------|
| 顶点变形 | **Shape Keys** (直接映射) | **可以** |
| 骨骼变形 | mmd_root.bone_morphs 自定义属性 | 通过 View/Apply 工作流 |
| UV 变形 | 自定义属性 + 临时 UV 映射 | 仅编辑 |
| 材质变形 | mmd_root.material_morphs 自定义属性 | **不可以** |
| 组合变形 | 自定义属性 | 引用其他变形 |

所有非顶点变形数据通过导入/导出循环保留，即使 Blender 不原生评估它们。

SDEF 变形通过 3 个特殊 Shape Keys 实现：`mmd_sdef_c`, `mmd_sdef_r0`, `mmd_sdef_r1`，加上驱动器系统 (`mmd_sdef_driver()`) 实时计算。

#### 材质转换

`FnMaterial` 类和 `MMDMaterial` 属性组管理材质系统：

```
MMD 材质                          Blender 节点图
┌───────────────┐                ┌─────────────────────────┐
│ 漫反射 (RGBA) │ ──────────→   │ MMDShaderDev 节点组      │
│ 高光 (RGB+强度)│ ──────────→   │ (组合漫反射/环境/高光)    │
│ 环境光 (RGB)   │ ──────────→   │                         │
│ 基础纹理       │ ──────────→   │ 纹理槽 0: 漫反射纹理    │
│ 球面贴图       │ ──────────→   │ 纹理槽 1: 环境贴图      │
│ Toon 纹理     │ ──────────→   │ Toon 纹理接口           │
│ 描边设置       │ ──────────→   │ Solidify 修改器 + 描边材质│
└───────────────┘                └─────────────────────────┘
```

**材质转换操作：**
- `ConvertMaterialsForCycles` → Cycles 兼容着色器图
- `ConvertMaterials` → Principled BSDF (Blender 原生)
- `ConvertBSDFMaterials` → 从标准 BSDF 恢复为 MMD 节点结构
- `MergeMaterials` → 合并共享相同纹理的材质

**局限：** 环境光显示仅粗略近似。Toon 纹理在 Blender 视口中无法精确渲染。材质编辑必须通过 mmd_tools 自定义属性进行，Blender 原生材质 UI 的修改不会被导出。

#### 物理转换

**刚体：**
- 三种模式映射为 STATIC / DYNAMIC / DYNAMIC_BONE
- 碰撞形状生成为可见网格
- 通过 `CHILD_OF` 约束附加到骨骼
- 物理属性映射到 Blender `rigid_body` 属性

**关节：**
- 使用 Blender 的 `GENERIC_SPRING` 刚体约束类型
- 控制 6 个自由度 + 弹簧刚度值

**碰撞系统挑战：** MMD 定义"不碰撞"的刚体组；Blender 定义"碰撞"的刚体组。mmd_tools 使用 `NON_COLLISION_CONSTRAINT` 对象来禁用指定对之间的碰撞——这是一个基于约束的笨重方案，会显著降低复杂模型的性能。

**Build/Clean 生命周期：** 物理必须在模拟/渲染前显式构建，之后清理。通过 Blender 标准物理 UI 的修改不会保留也不会导出。

### 4.3 PMX 导出管线

入口：`ExportPmx` 算子。核心类：`__PmxExporter` (`mmd_tools/core/pmx/exporter.py`)。

**网格处理流程：**

```
1. 冻结所有 Shape Key 权重 → 捕获未变形基础网格
2. 应用修改器评估网格
3. bmesh.ops.triangulate() 三角化所有面
4. 在 UV 接缝处拆分顶点 (阈值 < 0.0001)
   → PMX 每个顶点索引只允许一组法线/UV
5. 逐个评估 Shape Key (权重=1.0) 计算顶点偏移增量
```

**骨骼导出：** 按层级深度排序（父先于子），过滤影子骨骼，IK X 轴角度限制翻转符号以适应坐标系。

**顶点排序：** 通过 `mmd_vertex_order` 顶点组保留原始导入顺序。

**材质排序：** 按到模型质心的平均距离排序（中心优先），确保 alpha 混合正确。

**纹理处理：** `copy_textures=True` 时，所有引用纹理复制到 `textures/` 子目录。

### 4.4 VMD 动作导入导出

#### VMD 导入

核心类：`VMDImporter` (`mmd_tools/core/vmd/importer.py`)。

**骨骼动画坐标转换：**
- `makeVMDBoneLocationToBlenderMatrix()` 构建 4×4 矩阵，在骨骼局部坐标系中执行 Y/Z 轴互换
- `convertVMDBoneRotationToBlender()` 从 VMD 四元数提取轴角，取反并交换 Y/Z 轴，返回归一化四元数
- `__fixRotations()` 通过取反与前帧距离更远的四元数来防止 360 度伪影

**贝塞尔插值映射：** VMD 的 64 字节贝塞尔曲线数据映射到 Blender 的 BEZIER 手柄类型，检测线性情况自动使用 LINEAR 插值。

**相机动作：** 将相机包装为双对象装配（父空物体 + 子相机）。

#### VMD 导出

根据选择确定导出内容：Root Empty → 完整模型动画，Armature → 仅骨骼，Mesh → 仅 Shape Key，MMD Camera → 相机。

**局限：**
- 插值曲线**不导出**（仅导入）
- 仅支持 F-curves，不支持 Drivers 和 NLA tracks
- 旋转插值可能看起来不正确（MMD 对所有旋转通道使用相同插值，Blender 分别处理）
- 使用 Drivers/NLA 的动画必须先烘焙为新 Action

### 4.5 核心技术挑战

| 挑战 | 详情 |
|------|------|
| **坐标系差异** | MMD 左手Y上 vs Blender 右手Z上。所有 3D 数据需 Y/Z 轴互换。UV V轴翻转。法线导出时取反。 |
| **骨骼朝向差异** | MMD 骨骼是点（仅位置），Blender 骨骼是线段（头+尾）。需计算尾部位置。 |
| **IK 解算器差异** | Blender 的 IK 解算器与 MMD 不同，产生明显不同的腿/手臂姿势。需影子骨骼作间接层。 |
| **材质/着色器翻译** | MMD 固定功能 Toon 着色 vs Blender 节点式 PBR。环境光仅粗略近似。Toon 纹理渲染不精确。 |
| **碰撞组逻辑反转** | MMD 定义非碰撞组，Blender 定义碰撞组。需大量 rigid body 约束作变通，严重影响性能。 |
| **权重限制** | MMD 限制 BDEF4（每顶点最多 4 骨骼），Blender 无限制。超额权重静默丢弃并重新归一化。 |
| **SDEF 非原生** | Blender 不原生支持 SDEF，需 Shape Key + Driver 变通方案。 |

### 4.6 插件代码架构

```
blender_mmd_tools/
├── mmd_tools/                    # 主插件模块
│   ├── __init__.py               # 注册, 自动加载系统
│   ├── m17n.py                   # 翻译 (日/中/英)
│   ├── bpyutils.py               # Blender Python API 辅助
│   ├── cycles_converter.py       # Cycles 材质转换
│   ├── core/                     # 核心功能
│   │   ├── pmx/
│   │   │   ├── importer.py       # PMXImporter 类
│   │   │   └── exporter.py       # __PmxExporter 类
│   │   ├── pmd/                  # PMD 格式 (旧版)
│   │   ├── vmd/
│   │   │   ├── __init__.py       # 数据结构 (BoneFrameKey 等)
│   │   │   └── importer.py       # VMDImporter 类
│   │   ├── vpd/                  # VPD 姿势格式
│   │   ├── sdef.py               # SDEF 变形系统
│   │   ├── model.py              # Model 类 (层级, build/clean)
│   │   ├── material.py           # FnMaterial 类
│   │   └── bone.py               # FnBone 类
│   ├── operators/                # Blender 算子定义
│   │   ├── fileio.py             # 导入/导出算子
│   │   ├── sdef.py               # SDEF 绑定/解绑
│   │   └── rigid_body.py         # 物理算子
│   ├── panels/                   # UI 面板定义
│   ├── properties/               # 自定义属性组
│   │   ├── root.py               # MMDRoot 属性
│   │   ├── bone.py               # MMDBone 属性
│   │   ├── material.py           # MMDMaterial 属性
│   │   └── rigid_body.py         # MMDRigid, MMDJoint 属性
│   └── externals/                # 第三方依赖
└── docs/                         # 文档
```

### 4.7 已知局限性

- IK 解算器差异产生明显不同的姿势
- 碰撞掩码变通方案严重影响性能
- 骨骼局部轴与 Blender X 镜像编辑不兼容
- 材质变形无法通过 VMD 导出
- VMD 插值曲线不导出（仅导入）
- 旋转插值伪影（per-channel vs unified）
- BDEF4 权重上限导致静默丢弃
- Toon 纹理在 Blender 视口中渲染不精确
- 骨骼变形导出的位置/旋转偏移缺少坐标系转换（TODO 状态）
- 不支持 MQO 导入/导出，不支持 PMD 导出
- 不支持 FX 效果
- 不支持 Drivers 和 NLA tracks 的 VMD 导出

---

## 五、模型转换为 MMD 的行业方案

### 5.1 直接转换工具

#### 5.1.1 PMX Editor 手动转换

- 可直接导入 OBJ 文件（仅网格）并另存为 PMX
- **不支持** FBX, glTF 等现代格式的直接导入
- 主要作为最终精调工具，处理从其他工具导出的 PMX
- 提供完整的骨骼/物理/变形/材质编辑能力

#### 5.1.2 Blender + mmd_tools

- 当前最通用的转换工具链
- 可导入 Blender 支持的所有格式（FBX, OBJ, glTF, DAE 等），通过 mmd_tools 导出为 PMX
- 提供 "Convert Model" 功能创建 MMD 兼容骨架
- 需要手动或半自动完成骨骼重命名、IK 设置、变形创建、材质配置、物理搭建

#### 5.1.3 Metasequoia

- 日本 3D 建模软件，历史上在 MMD 社区广泛使用
- 通过插件支持 PMD 格式导出（需付费完整版）
- 主要用于网格建模，骨骼和物理通常在 PMX Editor 中后续设置

#### 5.1.4 3ds Max / Maya

- 无原生 PMX 导出
- 需要通过 FBX 导出 → Blender (mmd_tools) 中转 → PMX Editor 精调
- 3ds Max 有 MarioKart64n 的 MaxScript 可导入 PMX
- Maya 有 MMD4Maya 插件可导入 PMX（基于 pmx2fbx.exe）

#### 5.1.5 Xismo/Xismo2

- 免费 3D 建模软件（Windows/Mac）
- **内置 PMX 原生导出**——关键差异化特性
- 面向初学者，轻量稳定
- 适合从零建模，不适合格式转换

### 5.2 按源格式分类的方案

#### FBX → PMX

```
推荐流程:
FBX → [Blender 导入] → [mmd_tools 转换骨架] → [骨骼重命名] → [PMX 导出] → [PMX Editor 精调]
```
无专用单步转换工具，必须通过 Blender 中转。

#### VRM → PMX

| 工具 | 类型 | 特点 | 状态 |
|------|------|------|------|
| **Vroid2Pmx** | 独立程序 | 推荐，头发纹理问题较少 | BowlRoll (bowlroll.net/file/267190) |
| **VRM2PMXConverter** | 独立程序 | 一键转换，保留物理/骨骼/变形 | 不再活跃更新 |
| **vrm2pmx-md** | 浏览器工具 | 在线预览转换 | nicodan-mmd.github.io/vrm2pmx-md |
| **Blender + CATS** | Blender 工作流 | 更多控制，可编辑优化后导出 | 活跃 |

#### VRoid Studio → MMD

**快速路径（约 3 步）：**
1. VRoid Studio 导出 VRM
2. 加载到 Vroid2Pmx / VRM2PMXConverter
3. 转换完成

**精细路径：**
1. VRoid Studio 导出 VRM → Blender (CATS 导入) → 编辑优化 → mmd_tools 导出 PMX

**转换后通常需要：** 骨骼组创建、骨骼/变形重命名、衣物穿模修复、头发纹理修复、物理参数调优。

#### Unity 人形模型 → MMD

- **UnityPMXExporter** (github.com/croakfang/UnityPMXExporter)：可从 Unity Editor 或运行时导出 PMX
  - 右键层级面板对象 → "Export PMX Model"
  - 运行时：`ModelExporter.ExportModel(Target, Path)`
  - 问题：Dynamic Bone 碰撞体生成过大刚体，物理质量差

#### glTF/GLB → PMX

- **Blender 中转：** glTF 导入 → mmd_tools 转换 → PMX 导出
- **modelconv** (github.com/binzume/modelconv)：Go 命令行工具，支持多格式双向转换，含物理支持
- 大多数在线转换器仅支持 PMX→glTF 方向

#### OBJ → PMX

最简方案：PMX Editor 直接打开 OBJ → 另存为 PMX（仅网格，无骨骼/物理/变形）。

#### XNALara/XPS → PMX

- Blender + CATS（含 XPS 导入支持）+ mmd_tools
- MarioKart64n 直接转换器
- 手动 Blender 工作流

### 5.3 自动化/半自动化工具

#### CATS Blender Plugin

**仓库：** github.com/teamneoneko/Cats-Blender-Plugin（维护分支）

支持导入格式：MMD, XNALara, Mixamo, Source Engine, Unreal Engine, DAZ/Poser, Rigify, Sims 2, Motion Builder, 3DS Max

**一键功能：**
- **Fix Model**：骨骼重父子、删除不必要骨骼、重命名/翻译、权重混合、髋部旋转修复、网格合并
- **Merge Weights**：将骨骼影响转移给父级
- **Visemes Generator**：从 3 个基础口型生成 15 个口型 Shape Keys
- **Eye Tracking**：自动创建眼球运动和眨眼
- **Smart Decimation**：保持 Shape Keys 的减面
- **Texture Atlas**：合并纹理减少 Draw Calls

**注意：** CATS 主要为 VRChat 优化设计（MMD→VRChat 方向），导出 PMX 仍需 mmd_tools。

#### mmd_tools_helper

**仓库：** github.com/Hogarth-MMD/mmd_tools_helper

mmd_tools 的伴侣插件：
- 一键批量骨骼重命名（在多种骨架命名约定间转换）
- 一键添加 MMD 腿部/脚部 IK
- 一键创建显示面板组
- 支持 Mixamo、Unity Humanoid、DAZ 等多种骨架命名标准

#### 其他专用工具

| 工具 | 用途 | 仓库 |
|------|------|------|
| **KKPMX** | Koikatsu/Sunshine 角色直接导出 PMX | github.com/CazzoPMX/KKPMX |
| **Nuthouse01 Scripts** | PMX/VMD Python 批处理脚本（翻译、清理、优化） | github.com/Nuthouse01/PMX-VMD-Scripting-Tools |
| **ffxiv_mmd_tools_helper** | FFXIV → MMD 专用转换 | github.com/wikid24/ffxiv_mmd_tools_helper |
| **modelconv** | Go 命令行多格式转换（含物理） | github.com/binzume/modelconv |
| **Pmx2Fbx** | PMX → FBX 单向转换 (C#) | github.com/anydream/Pmx2Fbx |

#### 在线转换器

| 服务 | 网址 | 说明 |
|------|------|------|
| 3DPEA | 3dpea.com | 浏览器，~5秒，不存文件 |
| AnyConv | anyconv.com | 批量转换 |
| ImageToStl | imagetostl.com | 在线服务 |

**警告：** 在线转换器仅处理网格和基础材质，丢失物理、IK、变形、骨骼约束等所有 MMD 特有数据。不适合生产级 MMD 模型。

### 5.4 转换核心挑战

#### 骨骼映射/重定向

MMD 使用特定的日文骨骼名称标准。必需骨骼：

| 日文名 | 英文名 | 角色 |
|--------|--------|------|
| 全ての親 | Mother of All | 根骨骼 |
| センター | Center | 中心定位 (骨骼 #0) |
| グルーブ | Groove | 额外中心控制 |
| 上半身 | Upper body | 躯干 |
| 首 | Neck | 颈 |
| 頭 | Head | 头 |
| 左/右肩 | L/R Shoulder | 肩 |
| 左/右腕 | L/R Arm | 上臂 |
| 左/右ひじ | L/R Elbow | 肘 |
| 左/右手首 | L/R Wrist | 腕 |
| 左/右足 | L/R Leg | 大腿 |
| 左/右ひざ | L/R Knee | 膝 |
| 左/右足首 | L/R Ankle | 踝 |
| 左/右足ＩＫ | L/R Leg IK | 脚部 IK 控制器 |
| 左/右つま先ＩＫ | L/R Toe IK | 脚趾 IK 控制器 |
| 両目 | Eyes | 统一眼球控制 |

不同骨架标准（Mixamo, Unity Humanoid, DAZ 等）使用完全不同的命名和层级，自动映射工具可处理大部分但缺失骨骼需手动创建。

#### 材质/着色器转换

现代 3D 软件使用 PBR 材质，需手动近似转换为 MMD 的固定功能模型：
- 推荐设置（纹理为主的模型）：漫反射 1.0, 环境光 0.4, 高光 0.2~0.3, 高光大小 0.4~0.5

#### 物理搭建

- 需要为头发、衣物、裙子等设置刚体链 + 关节
- 自动生成的物理通常需要大量手动调优
- 孤立关节（未连接两个刚体）会导致 MMD 崩溃

#### IK 链设置

最少需要 4 个 IK 骨骼：左/右腿IK + 左/右脚趾IK。
隐藏的脚趾骨骼（左/右つま先）必须存在作为目标，即使不绑定顶点。

### 5.5 方案质量对比表

| 层级 | 方案 | 质量 | 自动化程度 | 适用场景 | 时间成本 |
|------|------|------|-----------|----------|----------|
| **Tier 1 最佳** | Blender + mmd_tools + PMX Editor (手动) | ★★★★★ | 低 | 生产级模型、自定义角色 | 数小时~数天 |
| **Tier 2 高** | Blender + CATS + mmd_tools (半自动) | ★★★★☆ | 中 | 批量转换已绑定模型 | 1~4小时 |
| **Tier 2 高** | mmd_tools_helper + mmd_tools (专用自动化) | ★★★★☆ | 中高 | 熟悉 Blender 的常规转换 | 30分~2小时 |
| **Tier 3 良** | VRM2PMXConverter / Vroid2Pmx (VRM专用) | ★★★☆☆ | 高 | VRoid Studio 用户快速出模 | 5~30分钟 |
| **Tier 3 良** | KKPMX (Koikatsu 专用) | ★★★☆☆ | 高 | Koikatsu 角色创建者 | 10~30分钟 |
| **Tier 3 良** | UnityPMXExporter (Unity 专用) | ★★☆☆☆ | 高 | 提取 Unity 项目模型 | 5~15分钟 |
| **Tier 4 基础** | 在线转换器 | ★☆☆☆☆ | 最高 | 快速网格预览 | 即时 |
| **Tier 4 基础** | modelconv (命令行) | ★★☆☆☆ | 最高 | 批处理脚本管线 | 即时 |
| **从零建模** | Xismo (原生 PMX 导出) | ★★★★★ | N/A | 从零创建 MMD 模型 | 数天~数周 |
| **从零建模** | Metasequoia (原生 PMD 导出) | ★★★★☆ | N/A | 日本用户从零创建 | 数天~数周 |

### 5.6 推荐工作流

#### 最佳质量流程（适用于任何源格式）

```
┌──────────────────────────────────────────────────────────────┐
│ 源软件 (任何 3D 软件)                                         │
│  └─→ 导出 FBX                                                │
│       └─→ Blender 导入                                        │
│            ├─→ mmd_tools "Convert Model" 创建 MMD 骨架         │
│            ├─→ mmd_tools_helper 批量骨骼重命名                  │
│            ├─→ 添加缺失必需骨骼 (center, groove, mother)        │
│            ├─→ 设置 IK 链 (腿、可选手臂)                       │
│            ├─→ 创建/转移 Shape Keys (变形)                     │
│            ├─→ 配置 MMD 材质属性                               │
│            ├─→ 搭建物理 (刚体 + 关节)                          │
│            ├─→ 添加显示面板组                                   │
│            └─→ File > Export > PMX                             │
│                 └─→ PMX Editor 最终精调                        │
│                      ├─→ 错误检查                              │
│                      ├─→ 物理参数调优                          │
│                      ├─→ 显示枠整理                            │
│                      └─→ 变形分类排序                          │
└──────────────────────────────────────────────────────────────┘
```

#### 快速 VRM/VRoid 转换流程

```
VRoid Studio → 导出 VRM → Vroid2Pmx → PMX → PMX Editor 清理
```

#### 批量自动化流程

```
多个模型 → Blender + CATS (Fix Model) + mmd_tools → 批量 PMX 导出
```

#### 核心结论

**没有任何单一工具能从任意源格式直接生成可用的生产级 PMX 模型。** 每条转换路径都需要不同程度的手动 PMX Editor 精调。工具链选择取决于：

1. **源格式** — 决定了入口工具
2. **质量要求** — 决定了手动工作量
3. **批量需求** — 决定了自动化程度
4. **技能水平** — 决定了工具复杂度的接受度

对于大多数场景，**Blender + mmd_tools + PMX Editor** 的三件套是最通用、社区支持最广泛的黄金标准方案。

---

## 附录：参考资源

### 格式规范
- PMX 2.0/2.1 规范: https://gist.github.com/felixjones/f8a06bd48f9da9a4539f
- PMX 2.0 规范 (DeXP): https://gist.github.com/DeXP/16ccdd09841bdc1961e0
- VMD 格式: https://mikumikudance.fandom.com/wiki/VMD_file_format
- babylon-mmd 文档: https://noname0310.github.io/babylon-mmd/docs/

### 工具仓库
- mmd_tools: https://github.com/MMD-Blender/blender_mmd_tools
- CATS Plugin: https://github.com/teamneoneko/Cats-Blender-Plugin
- mmd_tools_helper: https://github.com/Hogarth-MMD/mmd_tools_helper
- UnityPMXExporter: https://github.com/croakfang/UnityPMXExporter
- KKPMX: https://github.com/CazzoPMX/KKPMX
- Nuthouse01 Scripts: https://github.com/Nuthouse01/PMX-VMD-Scripting-Tools
- modelconv: https://github.com/binzume/modelconv
- ffxiv_mmd_tools_helper: https://github.com/wikid24/ffxiv_mmd_tools_helper
- Pmx2Fbx: https://github.com/anydream/Pmx2Fbx

### 社区资源
- LearnMMD: https://learnmmd.com
- MikuMikuDance Wiki: https://mikumikudance.fandom.com
- PMX Editor 文档: https://github.com/MaxiinR/PMX-Editor-Documentation
- Blender Extensions (mmd_tools): https://extensions.blender.org/add-ons/mmd-tools/
