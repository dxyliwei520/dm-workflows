# DM 工作流合集（ComfyUI Workflows）

自用的 ComfyUI 工作流备份仓库，换机/重装后直接导入即可。

> 环境：ComfyUI 0.46.0+ / Python 3.13 / PyTorch 2.14 + CUDA 13 / 前端 1.59.6
> 共 **89 个**工作流，7.6 MB

## 目录结构

```
workflows/
├── main/     51 个  主力工作流（LTX2.5 / MiniMax H3 / FLUX / SAM / 微软3D / xai 系列）
├── qwen21/    5 个  Qwen2.1 换头换腿（A/B/C/D 方案 + 换腿）
├── api/      29 个  API 版工作流（xai 系列 / MiniMax 模板 / Qwen 换头）
└── *.json     4 个  LTX2.3 图生视频、Qwen2.1 图像编辑/背景移除、MiniMax H3 (MMH3 fast)
```

## 常用工作流

| 文件 | 说明 |
|---|---|
| `ltx2.3-图生视频.json` | LTX 2.3 图生视频（720P，首尾帧控制） |
| `qwen2.1-图像编辑.json` | Qwen-Image-2.1 编辑（最多 10 张参考图，`<image1>`~`<image10>`） |
| `qwen2.1-背景移除.json` | Qwen-Image-2.1 背景移除（PNG 输出） |
| `main/ltx2.5 图生视频.json` | LTX 2.5 图生视频 |
| `main/MINImax H3 加速版.json` | MiniMax H3 加速版 |
| `main/视频超分辨率.json` | 视频超分 |
| `api/xai动作迁移API.json` | 动作迁移（API 版） |
| `MMH3 falst.json` | MiniMax H3 8 步加速版（FastH3 int8） |

## 使用方法

1. 打开 ComfyUI（`http://127.0.0.1:8188`）
2. 把 JSON 拖进浏览器，或「工作流 → 打开」选择文件
3. 按节点里的 **Note** 下载对应模型，放到 `models/` 对应子目录
4. 缺节点用 ComfyUI-Manager 补装（部分用到 DM 自制节点）

## 相关自定义节点

| 节点 | 仓库 |
|---|---|
| DM Tail Frames | [comfyui-dm-tail-frames](https://github.com/dxyliwei520/comfyui-dm-tail-frames) |
| DM 视频无缝拼接 | [comfyui-dm-video-stitch](https://github.com/dxyliwei520/comfyui-dm-video-stitch) |
| DM Paraformer ASR | [comfyui-dm-paraformer-asr](https://github.com/dxyliwei520/comfyui-dm-paraformer-asr) |
| DM 3D Viewer | [comfyui-dm-3d-viewer](https://github.com/dxyliwei520/comfyui-dm-3d-viewer) |

## 注意

- 工作流里的示例图片名（如 `Shot_20261202_165347_546.png`）是本地残留，导入后换成自己的
- 模型权重未上传（太大），按 Note 里的链接自行下载
- 本仓库只含工作流 JSON，**已扫描清理过 API Key / 密码**
- 部分 `main/` 里的老工作流可能依赖已下线的节点，导入后按提示补装

## 许可

MIT License，见 [LICENSE](LICENSE)。