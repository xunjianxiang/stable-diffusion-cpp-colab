# stable-diffusion.cpp Colab CUDA binaries

Prebuilt Linux x64 CUDA binaries of stable-diffusion.cpp for Google Colab GPU tiers T4, L4, G4, A100, and H100.

| Google Colab GPU | CUDA |
| --- | --- |
| T4 | 12.6.3 |
| L4 | 12.6.3 |
| G4 | 12.8.1 |
| A100 | 12.6.3 |
| H100 | 12.6.3 |

## Google Colab

Run this in a Colab shell cell after selecting a GPU runtime:

```bash
set -o pipefail
GPU_NAME=$(nvidia-smi --query-gpu=name --format=csv,noheader | head -n 1)
case "$GPU_NAME" in
  *RTX*PRO*6000*) GPU=G4 ;; *H100*) GPU=H100 ;; *A100*) GPU=A100 ;;
  *L4*) GPU=L4 ;; *T4*) GPU=T4 ;; *) echo "Unsupported GPU: $GPU_NAME" >&2; exit 1 ;;
esac
curl -fL "https://github.com/xunjianxiang/stable-diffusion-cpp-colab/releases/latest/download/stable-diffusion-cpp-${GPU}.tar.gz" | tar -xz
chmod +x stable-diffusion.cpp
./stable-diffusion.cpp --help
```

Download a model supported by the selected upstream version, then start the server with `./stable-diffusion.cpp -m /path/to/model`. These packages build the server API without the optional embedded web frontend.

## Maintenance

- **Add a GPU:** Add its `arch`, `gpu`, `cuda`, and `ubuntu` to `targets.json`, set `enabled` to `true`, and run **Build and publish stable-diffusion.cpp CUDA packages**. Existing assets in the release are skipped.
- **Change CUDA for one GPU:** Edit that target's `cuda` in `targets.json`. Run the workflow with `filter_gpus` set to its GPU name and `force_rebuild` enabled to replace that package.
- **Upgrade upstream:** Set `upstream_ref` in `targets.json` to a branch, tag, or full commit SHA, or pass `upstream_ref` to the workflow. A new upstream commit gets a separate `stable-diffusion-cpp-<12-character commit>` release by default. Leave `make_latest` enabled for the stable release.
- **Roll back:** Open the desired historical GitHub Release and use its tag in the download URL instead of `latest`. To make it the default Colab download again, mark that release as Latest in GitHub Releases.

Use `filter_gpus` (for example `G4` or `T4,L4`) to build selected GPUs. Successful packages are published even if another GPU build fails; rerunning skips those assets and builds the missing ones. Packages contain `stable-diffusion.cpp`, any built shared libraries, and `build-manifest.json`; each archive has a matching `.sha256` release asset.
