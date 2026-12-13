# setup-abla

`setup-abla` installs a released Abla toolchain in GitHub Actions without
building the compiler from source. It verifies the release checksum, reuses the
runner tool cache, adds `ablac` to `PATH`, and exposes `ABLA_HOME` and
`ABLA_SYSROOT` to later steps.

```yaml
steps:
  - uses: actions/checkout@v6
  - uses: AndreBaltazar8/setup-abla@v1
    with:
      version: '0.2.16'
  - run: ablac build app.ab -o build/app
```

Pin the action to a full commit SHA when the workflow needs an immutable supply
chain. The moving `v1` tag is provided for convenient updates.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `version` | `0.2.16` | Exact Abla release, without the leading `v`. |
| `token` | `github.token` | Token used for public GitHub release downloads. |
| `install-dependencies` | `true` | Install missing host build prerequisites on Ubuntu or Homebrew packages on macOS. |

## Outputs

| Output | Meaning |
| --- | --- |
| `version` | Exact installed compiler version. |
| `path` | Absolute toolchain root. |
| `cache-hit` | `true` when the matching toolchain was already cached on the runner. |

Linux x86-64 uses the portable Abla/LLVM/Binaryen release archive and the
runner's ordinary glibc development files; on a minimal Ubuntu runner the
action installs `build-essential` when needed. Intel and Apple Silicon macOS
use their native precompiled compiler and Homebrew-provided native libraries:
`llvm@23`, `lld@23`, `openssl@3` and `binaryen`. On Intel Macs, Homebrew no longer
provides current bottles for several dependencies. The action uses official
checksum-pinned Sonoma bottles for missing Z3 5.1.0, Binaryen 132, LLVM 23.1.0
and LLD 23.1.0, linking LLVM and LLD as `llvm@23` and `lld@23`.

The action installs Abla 0.2.16 and later, the releases built on LLVM 23.
Earlier releases link LLVM 21 and are not supported.
Windows x86-64 installs `abla-toolchain-x86_64-windows.zip` from Abla 0.2.68
onward. On `windows-11-arm`, select Abla 0.2.69 or later to install
`ablac-windows-arm64.zip`. Both packages contain `bin/ablac.exe`,
`bin/llvm-objcopy.exe` and `share/abla`, with no external LLVM or Windows SDK
required. The action verifies the checksum and release signature, adds
`bin` to `PATH` and sets `ABLA_HOME` and `ABLA_SYSROOT` in the runner's
path form. Both `bash` and `pwsh` can use the installed compiler.
An older release fails naming the missing asset. Linux ARM64 reports an
unsupported platform until Abla publishes that toolchain.

## Security

The action accepts only exact semantic versions, downloads over HTTPS from the
official `AndreBaltazar8/ablac` release, verifies the accompanying SHA-256
checksum, validates archive paths, and installs under `RUNNER_TOOL_CACHE`.
Release tags and action tags are separate: pinning this action by commit SHA is
the strongest workflow policy.

## License

MIT
