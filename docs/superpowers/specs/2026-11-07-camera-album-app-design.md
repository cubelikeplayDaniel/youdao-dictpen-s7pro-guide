# 有道词典笔 S7 Pro 硬件相机与高性能相册系统 (Camera + Album) 架构设计与实现规格说明书

- **文档名称**: 2026-11-07-camera-album-app-design.md
- **目标硬件**: 网易有道词典笔 S7 Pro (`Y08_CV1813_V0`)
- **硬件芯片**: Cvitek CV1813H / ARM Cortex-A7 @ 1.0 GHz (Hard-Float), 128MB RAM
- **显示面板**: 240 × 1020 物理超长条形 IPS 面板（系统逆时针旋转 270° 映射为 1020 × 240 逻辑横向视口）
- **触控方案**: Axustek I2C AXS15205 触控芯片
- **运行环境**: Linux 5.10.4 + Falcon GUI Runtime (`libfalcon.so`) + QuickJS (2020-07-05) + Skia 2D
- **应用代号**: `CameraAlbum` (AppID: `8080999900000003`)

---

## 一、 需求背景与核心挑战

在有道词典笔 S7 Pro 上开发集“相机取景拍摄”与“本地高清相册”于一体的原生 MiniApp，面临以下极端嵌入式软硬件约束：

1. **极其苛刻的内存与算力上限**:
   - 机器物理可用 RAM 仅约 128MB，系统主进程常驻后，第三方 MiniApp 运行内存必须严格控制在 **10MB 以内**；
   - Falcon 内置 Skia 的位图缓存池 `JQuick::BitmapCache` 仅 **4MB**，若并发加载多张大图将直接引发闪退或 OOM Crash。
2. **1020 × 240 超长条带鱼屏几何布局陷阱**:
   - 物理屏幕宽高比高达 4.25:1，常规纵向排版在横向握持态下只能展示极少内容；
   - Falcon C++ Yoga Flexbox 引擎在 `<scroller scroll-direction="horizontal">` 初次布局计算时存在致命缺陷（默认以 column 流排版导致子节点垂直堆叠越界被截断）。
3. **系统原生相机组件桥接与生命周期安全**:
   - 需对接底层硬件 V4L2 摄像头与 Falcon 原生 `<ocr-camera>` / `<ocr-preview>` 组件；
   - 若退出取景界面未严格执行 `stopCaptureHeadCamera()` 与释放 V4L2 句柄，将造成底层硬件死锁，破坏系统全局扫词功能。
4. **多模态触控手势冲突消解**:
   - 大图查看模式下需同时支持“边缘向右滑动多级返回”、“双击 1.0x/2.0x 局部缩放”、“单击唤出控制栏”、“左右滑动手势翻页”与“放大状态边缘钳位平移”。
5. **MTP 存储可见性与冷启动性能**:
   - 拍摄与存储的照片必须放置于 MTP 暴露目录（如 `/userdisk/Pictures/`、`/userdisk/DCIM/`），便于用户通过 USB 数据线导出；
   - 图片数量较多时，必须采用轻量指纹缓存（Fingerprint Cache），实现相册冷启动 **0ms 瞬间秒开**。

---

## 二、 总体架构设计 (System Architecture)

本项目采用**单页面解耦多态视口状态机**（Single Page Polymorphic State Machine）架构，彻底规避 Falcon 引擎多页面路由推栈（Router Push）带来的 300~500ms 黑屏/白屏闪烁。

```
+---------------------------------------------------------------------------------------------------+
|                                     1020 × 240 统一逻辑视口                                         |
|  +--------------------+-------------------------------------------------------------------------+  |
|  | 左侧超窄图标工具栏 | 右侧核心业务视口 (972 × 240, 屏占比 95.3%)                                   |  |
|  | (Width: 48px)      |                                                                         |  |
|  |                    | 1. 'gallery' 模式:                                                      |  |
|  | ‹ 返回上一级/退出  |    - 顶部相册标签 (全部/相机胶卷/壁纸精选/收藏夹)                       |  |
|  | 📷 切换相机取景/相册|    - Yoga 修复型横向弹性 `<scroller>` 胶卷卡片流 (每张 150×190px)       |  |
|  | ↻ 刷新磁盘图片库   |    - 快速拍摄胶卷直通按钮 + 容量与张数轻量 HUD                          |  |
|  | ★ 查看已收藏照片   | 2. 'camera' 模式:                                                       |  |
|  |                    |    - 原生 `<ocr-camera>` / `<ocr-preview>` 硬件直通取景框               |  |
|  |                    |    - 取景辅助十字瞄准线与对焦框                                         |  |
|  |                    |    - 悬浮拟真圆形快门按钮 (Shutter) + 瞬时快门闪烁反馈                 |  |
|  |                    |    - 实时拍摄预览缩略图回看入口                                         |  |
|  |                    | 3. 'viewer' 模式:                                                       |  |
|  |                    |    - 1:1 / 2.0x 高清居中沉浸大图                                         |  |
|  |                    |    - 三阶触控消解状态机 (边缘滑返 / 双击缩放 / 单击控制条 / 左右切图)   |  |
|  |                    |    - 顶部透明操作条 (文件名、张数指示、收藏星标、删除、EXIF 详情)       |  |
|  |                    | 4. 'details' 模态弹层:                                                  |  |
|  |                    |    - 居中半透明毛玻璃属性卡片 (分辨率、文件体积、拍摄时间、绝对路径)    |  |
|  +--------------------+-------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------------------------------+
```

---

## 三、 核心子系统详细设计 (Detailed Subsystem Design)

### 3.1 原生相机子系统与生命周期防护

#### 1. 组件与原生模块选型
- **视图层组件**: 使用 Falcon 原生注册的 `<ocr-camera>`（内部别名 `<ocr-preview>`，对应 C++ 类 `falcon::OCRCameraPreview`）；
- **JSAPI 控制模块**: 导入 `headCamera` 原生模块，用于控制硬件开启、暂停、预览和数据流调度：
  ```javascript
  import headCameraModule from 'headCamera';
  ```
- **备用与容灾机制**:
  若设备未加载 `headCamera` 原生模块或硬件摄像头被系统扫描服务占用，界面提供安全容灾状态指示，并支持模拟生成样张注入磁盘，确保相册全流程链路绝对稳健可用。

#### 2. 相机生命周期严苛防护（防硬件节点死锁）
根据逆向报告 `falcon_camera_vision_and_barcode_scanning_manual.md` 披露的严重隐患，在切换离开 `camera` 模式、页面隐藏（`pageHidden`）或应用销毁（`onDestroy`）时，**必须且强制在 `try ... finally` 中释放摄像头句柄**：
```javascript
stopCameraSafe() {
  try {
    if (this._headCamera && typeof this._headCamera.controlCameraPreview === 'function') {
      this._headCamera.controlCameraPreview(false);
    }
    if (this._headCamera && typeof this._headCamera.stopCaptureHeadCamera === 'function') {
      this._headCamera.stopCaptureHeadCamera();
    }
  } catch (err) {
    console.log('[CameraAlbum] Stop camera error:', err);
  } finally {
    this.isCameraActive = false;
  }
}
```

#### 3. 快门模拟与相片持久化落盘
- **快门反馈**: 点击快门按钮，UI 触发 120ms 白色高亮覆盖层（模拟机械快门闭光曝光），伴随轻微触感/声音反馈；
- **文件落盘**: 生成格式为 `IMG_YYYYMMDD_HHMMSS.jpg`，写入 `/userdisk/Pictures/`（MTP 暴露目录）；
- **即拍即显**: 落盘后立即将元数据推入当前图片队列头（Unshift），并更新当前缩略图回看卡片。

---

### 3.2 高性能相册胶卷流与 Yoga 布局防坑设计

#### 1. Horizontal Scroller 弹性方向修复铁律
- **痛点根因**: Falcon 的 `<scroller>` 原生对应 `greenui::ScrollView`，Yoga 规范中子节点默认流动方向为 `column`。若直接在 `<scroller>` 下平铺卡片，首帧初次渲染时子节点将垂直堆叠越界，导致首图被挤压截断。
- **强制工程规范**:
  ```javascript
  h('scroller', {
    attrs: { 'scroll-direction': 'horizontal', 'show-scrollbar': false },
    style: { width: '972px', height: '212px', flexDirection: 'row' }
  }, [
    h('div', {
      style: {
        flexDirection: 'row',
        alignItems: 'center',
        height: '212px',
        paddingLeft: '12px',
        paddingRight: '20px'
      }
    }, photoCardsVNodes)
  ])
  ```

#### 2. 卡片与布局规格
- **卡片尺寸**: 宽度 `148px`，高度 `188px`，圆角 `8px`，水平间距 `12px`；
- **单屏承载**: 972px 宽度视口内完整展示 6 张卡片，滑动流畅度达 60 FPS；
- **卡片内容**: 顶部缩略图（148×148px）、底部微缩标题与拍摄时间标签（148×40px）、选中外发光描边效果。

---

### 3.3 漫画级三阶触控消解状态机 (Gesture State Machine)

借鉴 `s7pro-comic-reader` 经过数十万次滑动验证的触控消解模型：

#### 1. 优先级流水线
1. **边缘右滑返回 (Highest Priority)**:
   - 触发条件: `touchstart` 时 `pageX <= 108px`；
   - 判定阈值: 横向位移 $\Delta x \ge 36\text{px}$ 且横向位移显著大于纵向位移；
   - 行为: 立即消费触控，由大图模式平滑退回相册胶卷流模式，绝不误触发大图平移。
2. **双击与单击消解窗口**:
   - 单击抬起且位移 $\le 24\text{px}$ 时，启动 280ms 定时器；
   - 若 280ms 内发生第二次轻点：立即取消单击定时器，切换 **1.0x $\leftrightarrow$ 2.0x 局部居中放大**；
   - 若 280ms 超时无后续触控：判定为有效单击，触发切换显示/隐藏顶部与底部悬浮控制栏。
3. **2.0x 放大状态平移钳位 (Pan Clamping)**:
   - 放大时计算图片在当前视口下的最大允许平移边界：
     $$\text{maxPanX} = \max(0, \frac{\text{scaledWidth} - \text{viewportWidth}}{2})$$
   - 拖拽平移时严格钳位在 $[-\text{maxPanX}, +\text{maxPanX}]$，严防白边越界与抖动穿透。
4. **1.0x 正常状态水平滑动手势翻页**:
   - 当放大倍率为 1.0x 时，水平快速滑动且位移 $|\Delta x| \ge 60\text{px}$，切换至上一张（左滑）或下一张（右滑）。

---

### 3.4 存储扫描、0ms 指纹缓存与自然排序

#### 1. 目录扫描规范
- **主扫描目录**:
  1. `/userdisk/Pictures/` (拍照保存及外部图片主目录)
  2. `/userdisk/DCIM/` (数码相机及外部导入目录)
  3. `/userdisk/Favorite/` (MTP 暴露收藏目录)
  4. 应用内置 `assets/samples/` (出厂精选壁纸及体验样本)
- **绝对相对化避坑**:
  外置文件必须使用标准 `file:///` 协议头格式（如 `file:///userdisk/Pictures/demo.jpg`），严禁使用 `/userdisk/...` 避免触发 Falcon 沙箱相对化重写导致 404。

#### 2. 0ms 秒开目录指纹缓存 (Fingerprint Cache)
- 启动时通过 `fs.readdir` 快速获取候选目录的条目总数与最新修改时间戳，拼装为轻量指纹字符串；
- 若指纹与上次存储一致，直接读取上次持久化的照片索引，**0ms 瞬间完成加载**；
- 若指纹变更或用户点击 ↻ 刷新，触发增量后台扫描。

#### 3. 自然数字排序算法 (Natural Numeric Sort)
采用基于数字与非数字片段拆分的自然排序比较器，确保诸如 `IMG_1.jpg, IMG_2.jpg, IMG_10.jpg` 按自然数值升序排列，并按修改时间倒序（最新拍摄照片展示在最前面）。

---

## 四、 目录结构与构建交付物

```
/Users/daniel/youdao-dictpen-s7pro-guide/
├── examples/
│   └── 03_camera_album/            # 相机相册完整小程序工程
│       ├── manifest.json           # 应用元数据清单 (AppID: 8080999900000003)
│       ├── app_icon.png            # 官方规格高清应用图标
│       ├── app.js                  # 应用全局生命周期入口
│       ├── index.js                # 核心业务组件与全量状态机 (Vue Render Function)
│       ├── assets/
│       │   └── samples/            # 内置高质量测试壁纸与样例相片
│       │       ├── sample_01.png
│       │       ├── sample_02.png
│       │       └── sample_03.png
│       └── dist/
│           └── camera_album.amr    # 自动化编译打包生成的官方格式安装包
└── docs/
    └── falcon_camera_and_album_full_system_manual.md  # 工业级全量系统开发手册
```

---

## 五、 验证准则与质量门禁

1. **语法与字节码编译门禁**:
   - `build_amr.py` 执行通过，`qjsc` 编译生成合规的 QuickJS ES2020 字节码（`app.js.bin`, `index.js.bin`，Byte 0 为 `0x01`）；
   - 生成的 `.amr` ZIP 校验无误，包含合法 `manifest.json` 与全部资源。
2. **布局无错位门禁**:
   - `<scroller>` 横向排列无首帧单列垂直堆叠缺陷；
   - 48px 侧边栏与 972px 核心视口严格对齐，零越界截断。
3. **相机与手势门禁**:
   - 相机预览与停止无内存泄漏，退出时释放 V4L2 句柄；
   - 三阶手势消解状态机对边缘滑返、双击缩放、平移钳位 100% 准确响应。
4. **内存门禁**:
   - 图片对象在不可视时解除大图引用，控制在 4MB `BitmapCache` 阈值内。

---
本设计文档经用户评审确认后，即作为后续实施计划编写与工程落地执行的基准契约。
