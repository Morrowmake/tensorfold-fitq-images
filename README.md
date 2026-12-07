# tensorfold-fitq-images

Reproducible, digest-pinned CUDA container images for serving FITQ checkpoints with [TensorFold](https://github.com/ashhart/TensorFold) on NVIDIA Ampere GPUs (`sm_80` CMP 170HX / A100 and `sm_86` RTX 3090).

## Images

Published to `ghcr.io/morrowmake/tensorfold-fitq` from GitHub-hosted `ubuntu-24.04` runners via [`.github/workflows/release-image.yml`](.github/workflows/release-image.yml) with signed GitHub build provenance attestations:

| Tag | Dockerfile | Base TensorFold | Targets | Models |
|---|---|---|---|---|
| `qwen4-1.3.10-ampere` | [`Dockerfile.qwen4`](Dockerfile.qwen4) | `v1.3.10` (`2866350d5c`) | `sm_80`, `sm_86` | `Qwen4-35B-A3B` FITQ + DFlash2 |
| `inkling2-1.3.7-ampere` | [`Dockerfile.inkling2`](Dockerfile.inkling2) | `v1.3.7` (`420bd93fbe`) | `sm_80`, `sm_86` | `Inkling-2-Mini` FITQ + DFlash2 |

Both images pin:
- CUDA build (`nvidia/cuda:13.3.1-devel-ubuntu24.04`) and runtime (`nvidia/cuda:13.0.1-runtime-ubuntu24.04`) base digests,
- Zig `0.17.0` tarball SHA-256,
- Upstream TensorFold and XGrammar (`v0.2.8`) commit SHAs,
- Checked-in patch series under `patches/qwen4/` and `patches/inkling2/` (applied cleanly with `git apply --check`),
- Pinned Qwen4 tokenizer release assets (SHA-256 verified) in `Dockerfile.qwen4`.

## Verifying Build Provenance

```bash
gh attestation verify oci://ghcr.io/morrowmake/tensorfold-fitq@sha256:<DIGEST> \
  --repo Morrowmake/tensorfold-fitq-images \
  --cert-identity-regex '^https://github.com/Morrowmake/tensorfold-fitq-images/\.github/workflows/release-image\.yml@refs/(?:heads/main|tags/v[0-9][0-9.]*)$' \
  --deny-self-hosted-runners
```

## License

Container build definitions and patch files are licensed under Apache-2.0 (see [`LICENSE`](LICENSE)). Upstream TensorFold and XGrammar retain their respective licenses inside `/opt/tensorfold/share/doc/tensorfold/`.
