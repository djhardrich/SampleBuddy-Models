# SampleBuddy Models

Converted model weights downloaded on demand by the SampleBuddy app (iOS and macOS).
This repository holds weights only, no app code.

Every file is fp16 [safetensors](https://github.com/huggingface/safetensors) for
[MLX](https://github.com/ml-explore/mlx-swift), with the architecture config stored in the
file's metadata (`config`). They were converted from the original PyTorch checkpoints; the
conversion scripts are in the SampleBuddy repository under `tools/convert/`.

| File (release `v1`) | Model | Stems | Original | License |
|---|---|---|---|---|
| `bs_roformer_4stem.safetensors` | BS-RoFormer (MUSDB18-HQ, ep 17, SDR 9.66) | drums, bass, other, vocals | [ZFTurbo/Music-Source-Separation-Training v1.0.12](https://github.com/ZFTurbo/Music-Source-Separation-Training/releases/tag/v1.0.12) | MIT, © Roman Solovyev (ZFTurbo) |
| `melband_roformer_vocals.safetensors` | Mel-Band RoFormer vocal model | vocals (other = mix − vocals) | [KimberleyJSN/melbandroformer](https://huggingface.co/KimberleyJSN/melbandroformer) | MIT, © KimberleyJensen |
| `drumsep_hdemucs.safetensors` | DrumSep (Hybrid Demucs) | kick, snare, cymbals, toms | [inagoy/drumsep](https://github.com/inagoy/drumsep) | MIT, © Iñaki Goyeneche |

The full license texts are in [`licenses/`](licenses). Conversion changes only the file
format and numeric precision (fp16); the trained parameters are otherwise unchanged.

## SHA-256

```
1672fe1b7242adfdca793742b84d0b9843a2974ec2dfd402d67d231130f584d0  bs_roformer_4stem.safetensors
c17103735d3e49f06e58032e4920c8a286713d924d57da9555a68e5deacef0b9  melband_roformer_vocals.safetensors
d51fd6ce39ff6b783e4efa00b7953e37645990544725197b958a198c82b04e90  drumsep_hdemucs.safetensors
```
