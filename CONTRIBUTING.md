# Contributing to singularity-runtime

## Issues

Report bugs and request features in the
[Singularity Desktop tracker](https://github.com/singularityos-lab/singularity-desktop/issues/new/choose).

The runtime follows the requirements declared by
[singularity-desktop](https://github.com/singularityos-lab/singularity-desktop).
Keep the image limited to the shared userland and session dependencies. The
Singularity binaries remain in the desktop image.

## Validation

```sh
cpak validate cpak.json
```

## License

By contributing you agree your changes will be released under
[GPL-3.0-only](LICENSE).

## Commit messages

Commits follow Conventional Commits:

```text
<type>: <subject>
```

Keep the subject short, lowercase and in English. Do not add co-author or
attribution trailers.

## Device- and environment-specific code

Code that exists only because of a specific device, architecture, firmware or environment must be marked on the line above it:

```
DEVICE-FIX(<scope>): <what breaks without this>
```

- `<scope>` is one of: `arm64`, `x86_64`, `uno-q`, `jetson`, `msm`, `nvidia`, `intel`, `amd`, `no-tpm`, `vm`, `u-boot`, `uefi`. A new scope is added to this list in the same pull request that first uses it.
- The text states what fails on that device without the code, not what the code does.
- Use the comment syntax of the file's language.
- This covers driver names, hardware probes, architecture constants, firmware quirks, boot-chain differences and anything gated on a specific environment.
- A pull request that adds or changes such code without the marker is not merged.
- `git grep -n "DEVICE-FIX("` lists every marker in the repository.
