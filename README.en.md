# DM ComfyUI Workflows

A backup collection of my ComfyUI workflows, ready to import after a reinstall.

> Tested with ComfyUI 0.46.0+, Python 3.13, PyTorch 2.14 + CUDA 13, frontend 1.59.6.

## Workflows

| File | Description |
|---|---|
| `workflows/ltx2.3-图生视频.json` | LTX 2.3 image-to-video (720p, first/last frame control) |
| `workflows/qwen2.1-图像编辑.json` | Qwen-Image-2.1 image editing with up to 10 reference images (`<image1>`…`<image10>`) |
| `workflows/qwen2.1-背景移除.json` | Qwen-Image-2.1 background removal (PNG output) |

## Usage

1. Open ComfyUI at `http://127.0.0.1:8188`
2. Drag a JSON file into the browser window (or Workflow → Open)
3. Download the models listed in each workflow's **Note** node into:
   - `models/diffusion_models/`
   - `models/text_encoders/`
   - `models/vae/`
   - `models/checkpoints/` (LTX)
4. Install any missing custom nodes with ComfyUI-Manager

## Related custom nodes

| Node | Repo |
|---|---|
| DM Tail Frames | [comfyui-dm-tail-frames](https://github.com/dxyliwei520/comfyui-dm-tail-frames) |
| DM Video Stitch | [comfyui-dm-video-stitch](https://github.com/dxyliwei520/comfyui-dm-video-stitch) |
| DM Paraformer ASR | [comfyui-dm-paraformer-asr](https://github.com/dxyliwei520/comfyui-dm-paraformer-asr) |
| DM 3D Viewer | [comfyui-dm-3d-viewer](https://github.com/dxyliwei520/comfyui-dm-3d-viewer) |

## Notes

- Example input filenames inside the workflows are local leftovers; replace them with your own images.
- Model weights are **not** included (too large) — follow the links in the Note nodes.
- No API keys or secrets are stored in these workflows.

## License

MIT, see [LICENSE](LICENSE).
