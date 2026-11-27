# stable-diffusion.cpp Colab CUDA binaries

Prebuilt Linux x64 CUDA binaries of stable-diffusion.cpp for Google Colab GPU tiers T4, L4, G4, A100, and H100.

| Google Colab GPU | Architecture | CUDA |
| --- | --- | --- |
| T4 | sm75 | 12.6.3 |
| L4 | sm89 | 12.6.3 |
| G4 | sm120 | 12.8.1 |
| A100 | sm80 | 12.6.3 |
| H100 | sm90 | 12.6.3 |

## Google Colab

Run this in a Colab shell cell after selecting a GPU runtime:

```bash
set -o pipefail
ARCH=$(nvidia-smi --query-gpu=compute_cap --format=csv,noheader | head -n 1 | tr -d '. ')
curl -fL "https://github.com/xunjianxiang/stable-diffusion-cpp-colab/releases/latest/download/stable-diffusion-cpp-sm${ARCH}.tar.gz" | tar -xz
chmod +x stable-diffusion.cpp
./stable-diffusion.cpp --help
```

Download a model supported by the selected upstream version, then start the server with `./stable-diffusion.cpp -m /path/to/model`. These packages build the server API without the optional embedded web frontend.

## Maintenance

- **Add a GPU:** Add its `arch`, `gpu`, `cuda`, and `ubuntu` to `targets.json`, set `enabled` to `true`, and run **Build and publish stable-diffusion.cpp CUDA packages**. Existing assets in the release are skipped.
- **Change CUDA for one GPU:** Edit that target's `cuda` in `targets.json`. Remove its existing archive from the current Release, then run the workflow to rebuild it.
- **Upgrade upstream:** Set `upstream_ref` in `targets.json` to a branch, tag, or full commit SHA. A new upstream commit gets a separate `stable-diffusion-cpp-<12-character commit>` Release automatically.
- **Roll back:** Open the desired historical GitHub Release and use its tag in the download URL instead of `latest`. To make it the default Colab download again, mark that release as Latest in GitHub Releases.

Run **Build and publish stable-diffusion.cpp CUDA packages** in GitHub Actions with no inputs. Successful packages are published even if another GPU build fails; rerunning skips those assets and builds the missing ones. Packages contain `stable-diffusion.cpp`, any built shared libraries, and `build-manifest.json`; each archive has a matching `.sha256` release asset.
