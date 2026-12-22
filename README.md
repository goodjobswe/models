# models

Model files used by our own software, kept here so a build can download them from a fixed address and check them
against a known checksum.

## birefnet-lite-768.onnx

[BiRefNet](https://github.com/ZhengPeng7/BiRefNet) by Peng Zheng et al., the light general model
([ZhengPeng7/BiRefNet_lite](https://huggingface.co/ZhengPeng7/BiRefNet_lite), Swin-T backbone), exported to ONNX
(opset 17) for a fixed 768 x 768 input instead of the usual 1024 x 1024. The weights are unchanged; only the input
size differs. On a CPU it runs in about 55 % of the time and memory of the 1024 export.

- Input `input_image`: float32 `[1, 3, 768, 768]`, RGB scaled to 0-1 and normalised with mean `[0.485, 0.456, 0.406]`
  and std `[0.229, 0.224, 0.225]`.
- Output `output_image`: float32 `[1, 1, 768, 768]`, logits (apply a sigmoid for the mask).
- SHA-256: `e7a7a519486120a2c20f68550ecc7dc5fa6e7a938a46ff67b1dc57966e24a851`
- Download: the release asset of [birefnet-lite-768-v1](../../releases/tag/birefnet-lite-768-v1).

Licence: MIT, as the original model (see [LICENSE](LICENSE)). All credit for the model goes to its authors:

> Peng Zheng, Dehong Gao, Deng-Ping Fan, Li Liu, Jorma Laaksonen, Wanli Ouyang, Nicu Sebe.
> Bilateral Reference for High-Resolution Dichotomous Image Segmentation. CAAI Artificial Intelligence Research, 2024.
