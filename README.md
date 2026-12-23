# Flux Dual-Pipeline Eye Detailer for ComfyUI

A ComfyUI workflow that repairs eyes in AI-generated portraits: flat irises, missing tear ducts, uneven or off-center pupils.

It works in two passes. FLUX.2 first redraws the whole face in high detail. Then only the eyes are cut out of that result and placed back into your original picture, so the face, the skin and the background stay exactly as they were.

![The left half of the portrait is the result, the right half is the original, with a close-up of each eye](docs/before-after.jpg)

<sub>One portrait with the compare slider in the middle: the result on the left, the original on the right.</sub>

## How it works

```mermaid
flowchart LR
    I[Your picture] --> F[Pass 1: FaceDetailer<br/>YOLO finds the face,<br/>FLUX.2 redraws it]
    F --> C[Color match<br/>to the original]
    F --> E[Pass 2: YOLO finds the eyes,<br/>SAM makes an exact mask,<br/>the edge is blurred]
    C --> M[Only the masked eyes<br/>go into the original]
    E --> M
    I --> M
    M --> R[Result and<br/>before / after slider]
```

![The whole workflow in ComfyUI](docs/workflow.jpg)

## How to use

1. Download [flux2-eye-detailer.json](flux2-eye-detailer.json) and drag it into ComfyUI.
2. Install the missing nodes with ComfyUI Manager and put the models into the folders below.
3. Choose your picture in **Load Image**.
4. **Change the eye color in the prompt.** It starts with `deep brown eyes`, so blue or green eyes would turn brown.
5. Run it. The last node shows the original and the result with a slider.

## Models

| File | Folder in `ComfyUI/models` | Where to get it |
|---|---|---|
| `flux2-dev.safetensors` (64 GB) | `diffusion_models` | [black-forest-labs/FLUX.2-dev](https://huggingface.co/black-forest-labs/FLUX.2-dev) |
| `mistral_3_small_flux2_bf16.safetensors` (36 GB) | `text_encoders` | [Comfy-Org/flux2-dev](https://huggingface.co/Comfy-Org/flux2-dev/tree/main/split_files/text_encoders) |
| `flux2-vae.safetensors` | `vae` | [Comfy-Org/flux2-dev](https://huggingface.co/Comfy-Org/flux2-dev/tree/main/split_files/vae) |
| `yolov12l-face.pt` | `ultralytics/bbox` | [akanametov/yolo-face](https://github.com/akanametov/yolo-face/releases/tag/1.0.0) |
| `Eyes.pt` | `ultralytics/bbox` | an eye detector for Ultralytics, for example [Eyes detection](https://civitai.com/models/150925) on Civitai |
| `sam_vit_h_4b8939.pth` (2.6 GB) | `sams` | [Segment Anything](https://github.com/facebookresearch/segment-anything#model-checkpoints) |

These are the full-size files, so the workflow needs a powerful GPU. Comfy-Org also has smaller fp8 versions of the model and the text encoder. Choose them in the loader nodes if memory is short.

## Custom nodes

[Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack), [Impact Subpack](https://github.com/ltdrdata/ComfyUI-Impact-Subpack), [KJNodes](https://github.com/kijai/ComfyUI-KJNodes), [rgthree](https://github.com/rgthree/rgthree-comfy)

## Settings worth knowing

| Setting | Value | What it changes |
|---|---|---|
| Denoise in FaceDetailer | 0.52 | Higher redraws the eyes more, lower stays closer to the original |
| Steps, sampler, Flux guidance | 25, Euler, 3.5 | Quality and how closely the prompt is followed |
| Color match | `hm-mkl-hm`, 0.78 | How strongly the new eyes take the colors of the original |
| Mask blur | 18, sigma 15 | How soft the border around the eyes is |

## License

The workflow is under the [MIT license](LICENSE). The models have their own licenses. FLUX.2 [dev] is published under a non-commercial license, so read it before using the results in paid work.
