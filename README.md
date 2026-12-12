# WINGSPAN

一部 22 秒的动画短片，风格名为「绘光」（painted light）：一只不起眼的素色小蛾、一只捕猎的蝙蝠，和两只巨大的光之眼。片中的一切均由本仓库的代码生成：模型、构成每张贴图的每一笔笔触、绑定、动画、特效、音效和配乐。没有使用任何下载的模型、贴图、动画或成品音效。

![colour script](docs/images/colour_script.jpg)

- 24 fps 下 528 帧，2048 x 858（2.39:1）
- [风格指南](docs/STYLE_GUIDE.md) 与 [研习的参考](docs/REFERENCES.md)
- 成片 `Wingspan.mp4`（H.264，50 MB，含最终混音）附在[最新 release](../../releases/latest) 上
- 不存入仓库（太大、或可再生成）：`assets/` 中的绘制贴图文件、渲染通道，以及 soundfont（见 `audio/sf/README.md`）

## 制作方式

| 阶段 | 做什么 | 位置 |
|---|---|---|
| 绘制 | 一支鬃毛笔刷引擎（NumPy 与 Numba）落下每张贴图、背景和眼睛绘图的每一笔 | `src/paint/` |
| 建模 | 蛾、蝙蝠、森林和主角枯木桩都由代码构建，带绑定和翅膀形变 | `src/geo/` |
| 场景 | Blender 组装世界，并在 EEVEE 中运行自定义的「绘光」着色器：三个光照通道（月亮和两只眼睛）由绘制的色带染色 | `src/blend/` |
| 动画 | 整部影片是时间的一个函数；镜头、蝙蝠、蛾、灯光和特效都来自它 | `src/anim/timeline.py` |
| 运动模糊 | 逐帧计划根据翅膀在屏幕上移动的距离选择快门和时间步长 | `src/anim/shutter.py` |
| 合成 | 绘制的天空与远景层、水、雾、体积光、手绘特效、泛光、调色和抖动，16 位 | `src/comp/` |
| 声音 | 配乐是 MIDI，用采样音色集渲染；所有音效均合成；混音并母带处理到 -16 LUFS | `src/sound/` |
| 交付 | 用 FFmpeg 编码，逐帧检查 | `scripts/` |

## 终检
每一帧都在联系表（`scripts/qc.py`）中审看，并做全分辨率抽查、时域指标（跳变、闪烁、裁切像素与非有限像素），以及对混音的频谱图和爆音检查。它发现五处不足，已修复并重渲染（重渲染 119 帧，另重新合成 32 帧）：

![before and after](docs/images/final_check.jpg)

- 快速振翅碎裂成阶梯状的重影：这些帧现在使用更短的快门和更细的时间步长
- 猛然一弹把眼斑抹糊了：更短的快门
- 逃离的蝙蝠在每次振翅底部像块布一样挂着：改为更慢、更张开的振翅，并向镜头倾斜
- 捕猎者在接近途中漂出了右边缘：重新打关键帧让它留在画面内
- 第一次被听到的鸣叫仅在一帧内掠过树皮：现在它扫过四帧

在交付文件上实测：22.000 秒，528 帧，音频 -16.15 LUFS，真峰值 -1.77 dBTP，无削波采样，无解码错误。未做的事：影片从未被实时完整观看过，声音是通过测量和频谱图判断的，没有用耳朵听。

## 渲染时间
任务简报给最终渲染留了 1.5 小时。在一台 24 GB 的 Mac 上总共花了约 79 分钟。

| | |
|---|---|
| 首次完整渲染（528 帧，40 采样），3D | 52 分 55 秒 |
| 首次完整合成 | 6 分 32 秒 |
| 修复轮：119 帧 3D | 17 分 41 秒 |
| 修复轮：145 帧合成 | 1 分 32 秒 |
| 声呐重新合成 | 约 40 秒 |
| **合计** | **约 79 分钟** |

用最终设置干净地跑一遍（这是估计，不是实测）应约需 70 分钟。

## 目录结构
- `src/geo/` 模型与绑定的数学（蛾、蝙蝠、森林、世界布局）
- `src/paint/` 鬃毛笔刷引擎，以及用它绘制的一切
- `src/blend/` Blender 场景组装、绘光着色器、渲染驱动
- `src/anim/timeline.py` 整部影片作为时间的函数；`src/anim/shutter.py` 逐帧运动模糊计划
- `src/comp/` 合成器与手绘特效
- `src/sound/` 配乐、合成音效、混音与母带
- `scripts/` 渲染、编码与质检工具

## 重建
机器上需要 Blender 5.1、FFmpeg 和 FluidSynth（默认是 macOS 路径；设置 `BLENDER` 和 `FFMPEG` 可覆盖），以及 `requirements.txt` 中的 Python 包。在 macOS 上编写并运行。

```bash
python3.12 -m venv .venv && .venv/bin/pip install -r requirements.txt
```

先下载 soundfont（`audio/sf/README.md`），然后绘制资产、写入声音并渲染：

```bash
cd src && for m in tex_moth tex_forest tex_eyes tex_bg tex_misc tex_bat; do ../.venv/bin/python -m paint.$m; done
```

```bash
cd src && ../.venv/bin/python -m sound.score && ../.venv/bin/python -m sound.mix
```

```bash
scripts/final.sh renders/final
```

```bash
scripts/encode.sh renders/final/out
```

唯一用到的采样乐器是 MuseScore General soundfont（MIT 许可），仅用于配乐。

## 许可
MIT，见 `LICENSE`。soundfont 是按自身许可单独下载的，不属于本仓库。
