# Depth-only inpainting for autonomous driving

How much of a missing surface can a model reconstruct from the surrounding depth alone? I removed rectangular regions covering 5–20% of KITTI depth maps and compared a U-Net, an autoencoder and classical inpainting methods. The models receive no RGB input.

[Project poster](Depth-Only%20Inpainting%20of%20Depth%20Maps%20for%20Autonomous%20Driving.pdf) · [Full report](Depth_Inpainting_Paper-1.pdf) · [Reconstruction examples](figures/) · [Training and evaluation notebook](train_visualize_evaluate.ipynb)

## Reconstruction example

![Withheld KITTI depth samples in pink above matching crops of ground truth and U-Net prediction](figures/KITTI-inpainting.png)

The pink samples were withheld from the model. The two panels below the mask show the same outlined region on a shared depth scale. The U-Net recovers the broad depth gradient but underestimates the distance to part of the background, visible where the orange band in the reference turns yellow-green in the prediction.

[Original mask](figures/unet_b10_sample0_holes.png) · [Full ground truth](figures/unet_b10_sample0_gt.png) · [Full prediction](figures/unet_b10_sample0_pred.png)

## Results

I evaluated the reconstructions on **5,482 held-out maps**. Global error measures performance across all evaluated pixels. Error inside the holes isolates the regions the model had to reconstruct.

| Method | RMSE inside holes ↓ | Global RMSE ↓ |
| --- | ---: | ---: |
| Iterative bilateral filter | 13.96 m | 7.04 m |
| Autoencoder | **5.36 m** | 3.04 m |
| U-Net without total variation loss | 5.76 m | 3.12 m |
| U-Net with total variation loss | 5.44 m | **2.88 m** |

The autoencoder had the lowest error inside the holes. The U-Net with total variation loss had the lowest global error. Adding that loss to the U-Net improved both measures. See the [full comparison](Depth_Inpainting_Paper-1.pdf) for the effect of skip connections on reconstruction quality.

## Setup

```bash
git clone https://github.com/jrai51/depth-only-inpainting.git
cd depth-only-inpainting
python -m pip install -r requirements.txt
```

Download the annotated depth maps from the [KITTI depth completion benchmark](https://www.cvlibs.net/datasets/kitti/eval_depth.php?benchmark=depth_completion) and extract them into `data_depth_annotated/` at the repository root. The [data utilities](utils/data_utils.py) load the depth maps and generate the synthetic occlusions.

## Run the experiment

Open [train_visualize_evaluate.ipynb](train_visualize_evaluate.ipynb) from the repository root. Sections 1 and 3 prepare the data, splits and metrics. Choose the remaining sections based on what you want to run.

- **Evaluate the trained models.** Put the [pretrained checkpoints](https://drive.google.com/drive/folders/1FYKc2KRopwvURJ8mZTvRWvKMtZuOMKDX?usp=drive_link) in `saved-models/`. Section 7 appears twice. Run the model imports in the first block and use the second for the three-model comparison.
- **Compare classical methods.** Run section 2 for the baseline functions and section 8 for evaluation.
- **Generate figures.** In section 9, point the U-Net checkpoint path to `saved-models/unet_depth_inpaint_frac50_finetuned.pt` if you used the layout above.
- **Train or fine-tune.** Section 4 trains a U-Net. Sections 5–6 cover separate fine-tuning runs. Section 5 requires a pretrained autoencoder. Its initial training run is outside this notebook. Check the output filenames before loading your own weights in section 7.

[Model definitions](models.py) · [Training logs](loss-history/) · [Figures](figures/)
