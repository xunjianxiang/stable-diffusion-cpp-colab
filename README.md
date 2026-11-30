# stable-diffusion.cpp Colab CUDA binaries

Prebuilt Linux x64 CUDA binaries of stable-diffusion.cpp for Google Colab GPU tiers T4, L4, A100, H100, and G4.

| Google Colab GPU | Architecture | CUDA 12 (`cu12`) | CUDA 13 (`cu13`) |
| --- | --- | --- | --- |
| T4 | sm75 | 12.6.3 | 13.0.3 |
| L4 | sm89 | 12.6.3 | 13.0.3 |
| A100 | sm80 | 12.6.3 | 13.0.3 |
| H100 | sm90 | 12.6.3 | 13.0.3 |
| G4 | sm120 | 12.8.1 | 13.0.3 |

## Google Colab

Run this in a Colab shell cell after selecting a GPU runtime (automatically detects both GPU architecture and the runtime's installed CUDA major version):

```bash
set -euo pipefail
ARCH=$(nvidia-smi --query-gpu=compute_cap --format=csv,noheader | head -n 1 | tr -d '. ')
CUDA_MAJOR=$(
  ldconfig -p 2>/dev/null | grep -oE 'libcublasLt\.so\.(13|12)\b' | head -n 1 | grep -oE '(13|12)' \
  || ls /usr/local/cuda/lib64/libcublasLt.so.13 /usr/local/cuda/lib64/libcublasLt.so.12 2>/dev/null | head -n 1 | grep -oE '(13|12)$' \
  || nvcc --version 2>/dev/null | grep -oE 'release (13|12)\.' | head -n 1 | grep -oE '(13|12)'
)
curl -fL "https://github.com/xunjianxiang/stable-diffusion-cpp-colab/releases/latest/download/stable-diffusion-cpp-cu${CUDA_MAJOR}-sm${ARCH}.tar.gz" | tar -xz
chmod +x stable-diffusion.cpp
./stable-diffusion.cpp --help
```

Download a model supported by the selected upstream version, then start the server with `./stable-diffusion.cpp -m /path/to/model`. These packages build the server API without the optional embedded web frontend.

## Maintenance

- **Add a GPU:** Add its `arch`, `gpu`, `cuda`, and `ubuntu` entries (for `cu12` and/or `cu13`) to `targets.json`, set `enabled` to `true`, and run **Build and publish stable-diffusion.cpp CUDA packages**. Existing assets in the release are skipped.
- **Change CUDA for one GPU:** Edit that target's `cuda` in `targets.json`. Remove its existing archive from the current Release, then run the workflow to rebuild it.
- **Upgrade upstream:** Set `upstream_ref` in `targets.json` to a branch, tag, or full commit SHA. A new upstream commit gets a separate `stable-diffusion-cpp-<12-character commit>` Release automatically.
- **Roll back:** Open the desired historical GitHub Release and use its tag in the download URL instead of `latest`. To make it the default Colab download again, mark that release as Latest in GitHub Releases.

Run **Build and publish stable-diffusion.cpp CUDA packages** in GitHub Actions with no inputs. Successful packages are published even if another GPU build fails; rerunning skips those assets and builds the missing ones. Packages contain `stable-diffusion.cpp`, any built shared libraries, and `build-manifest.json`; each archive has a matching `.sha256` release asset.
