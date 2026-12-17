# Building viogpu3d driver

This repository contains the kernel-mode part of the viogpu3d driver. This
fork builds it for Windows 11 ARM64 only; x64 and x86 builds are not
maintained here (see [Yttrium](https://github.com/arehnman/yttrium-virtio-gpu)
for those). The full driver package is assembled only when the Mesa user-mode
drivers from the [Mesa fork](https://gitlab.freedesktop.org/miles.buckton/mesa/-/tree/main)
(branch `main`) are available.

## Windows 11 ARM64

ARM64 builds need `MESA_PREFIX_ARM64`, which must contain `bin\viogpu_d3d10.dll`
(see `viogpu3d.vcxproj`). Build the `Win11 Release|ARM64` configuration of
`viogpu3d.sln`:

```powershell
msbuild viogpu3d.sln /t:Build /p:Configuration="Win11 Release" /p:Platform=ARM64 /p:MESA_PREFIX_ARM64="$env:MESA_PREFIX_ARM64"
```

The package is written to `viogpu\Install\Win11\ARM64`. For the complete,
working recipe, see [`.github/workflows/build-arm64.yml`](../../.github/workflows/build-arm64.yml).
It covers the MSVC `x64_arm64` cross file, the Meson options, disabling the
`d3d10` test, and test signing. The workflow builds the Vulkan driver with
`-Dvulkan-drivers=virtio` and `/experimental:c11atomics`, then copies the
installed `vulkan_virtio.dll` to `libvulkan_virtio.dll`, the name the package
expects.

### ARM64X user-mode drivers (x64-emulated apps)

x64 apps on Windows 11 ARM64 run emulated as ARM64EC processes and cannot load
the native arm64 Mesa DLLs. The package can additionally carry ARM64X builds of
the D3D UMD, the WGL ICD and the Venus ICD:

1. Build Mesa a second time for ARM64EC (see the "Configure and build Mesa
   (ARM64EC)" step of the workflow): the same options plus `-Dllvm=disabled
   -Degl=disabled -Dgles1=disabled -Dgles2=disabled`, `cl /arm64EC`, the
   regular MSVC `lib\arm64` libraries (they serve ARM64EC once the "MSVC
   ARM64EC build tools" component is installed), `tools\arm64x\msvc_arm64ec_wrap.py` as
   linker/archiver (Meson always passes `/MACHINE:ARM64`), and the patches in
   `.github/patches/arm64ec`.
2. From an arm64 MSVC environment, assemble the ARM64X DLLs:

   ```powershell
   tools\arm64x\make_arm64x.ps1 -NativeDir "$env:MESA_PREFIX_ARM64\bin" -EcDir <dir with the arm64ec viogpu_d3d10.dll, viogpu_wgl.dll, libvulkan_virtio.dll> -OutDir mesa_arm64x
   ```

   This writes `viogpu_d3d10_arm64x.dll`, `viogpu_wgl_arm64x.dll` (pure
   forwarders), `libvulkan_virtio_arm64x.dll` (loader stub, `vk_arm64x_stub.c`)
   and the matching `*_arm64ec.dll` payloads.
3. Add `/p:MESA_ARM64X_DIR=<path to mesa_arm64x>` to the msbuild command.

When all six files are present, the package installs each `*_arm64x.dll` to
System32 under the usual name (`viogpu_d3d10.dll`, `viogpu_wgl.dll`,
`libvulkan_virtio.dll`) next to its `*_arm64.dll` and `*_arm64ec.dll` payloads;
registry entries and the ICD JSON are unchanged. The INF lines are selected by
the `;@NATIVE@` / `;@ARM64X@` tags in `viogpu3d_arm64*.inx`
(`tools\prepare_package_inx.ps1 -Arm64x`). Without `MESA_ARM64X_DIR`, or with
an incomplete set (a build warning), the native ARM64 package is built
unchanged. In CI both ARM64X steps are best effort and never block the native
package.

## Neptune (`viogpu/viogpu3d_neptune` and `VIOGPU_UMD_DIR`)

Because `utmapp/viogpu-wddm` (`neptune`) and `arehnman/yttrium-virtio-gpu` use
incompatible `viogpum.h` ABIs, the Neptune kernel driver lives separately in
`viogpu/viogpu3d_neptune/` and packages to `viogpu\Install_Neptune\Win11\ARM64`.
In CI (`.github/workflows/build-arm64.yml`, job `build-neptune-arm64`), it is
paired with Triton (`neptune_umd.dll`) and the Neptune Venus driver
(`vulkan_virtio.dll`), both built from our Mesa fork
(`DEFAULT_NEPTUNE_MESA_REF`) in one build configured with `-Dneptune=true
-Dnpt_umd=ddi -Dvulkan-drivers=virtio`, and published as
`viogpu3d-neptune-arm64-win11.zip`.

Point `VIOGPU_UMD_DIR` to a flat directory containing:

- `neptune_umd.dll` (required)
- `vulkan_virtio.dll` (required)
- `virtio_icd.json` (required, with `"library_path": ".\\vulkan_virtio.dll"`)
- `neptune_umd_x86.dll` (optional, for 32-bit WOW64 apps; CI builds Triton
  with the MSVC `x64_x86` toolchain and stages it under this name)
- `neptune_umd_arm64.dll`, `neptune_umd_ec.dll`, `vulkan_virtio_arm64.dll`,
  `vulkan_virtio_ec.dll` (optional, for ARM64X)

Build the dependencies and `viogpu3d_neptune\viogpu3d.vcxproj`:

```powershell
msbuild ..\VirtIO\VirtioLib.vcxproj /t:Build /p:Configuration="Win11 Release" /p:Platform=ARM64
msbuild viogpusc\viogpusc.vcxproj /t:Build /p:Configuration="Win11 Release" /p:Platform=ARM64
msbuild viogpuap\viogpuap.vcxproj /t:Build /p:Configuration="Win11 Release" /p:Platform=ARM64
msbuild viogpu3d_neptune\viogpu3d.vcxproj /t:Build /p:Configuration="Win11 Release" /p:Platform=ARM64 /p:VIOGPU_UMD_DIR="C:\path\to\umd"
```

Without `VIOGPU_UMD_DIR`, the project compiles and links `viogpu3d.sys` only,
warns that the variable is not set, and assembles no package, because the INF
would list files that are not there. This lets the kernel driver be compiled
and debugged without the Mesa half. With it set, a missing required file, half
of an ARM64X pair, or a file that does not apply to the target platform fails
the build with a `VIOGPU_UMD_DIR: ...` error. The INF is regenerated on every
build to match the files present: each optional set adds its file entries, and
`neptune_umd_x86.dll` also adds `UserModeDriverNameWow`.

The INF registers no Direct3D 9 UMD: the D3D9 slot of `UserModeDriverName` is
the token `<>`, which dxgkrnl reads as "no driver", so Windows serves Direct3D
9 through D3D9On12 on top of `neptune_umd.dll`. Any other value in that slot
fails device creation or hides the adapter.

**Driver version.** Windows requires the Direct3D UMD's file version to equal
the INF `DriverVer`. The kernel driver's version is `STAMPINF_VERSION`, set
from `build\Driver.RHEL.props`; build Triton with the same number
(`-Dnpt_umd_version=...`). CI reads it with
`msbuild -getProperty:STAMPINF_VERSION` and passes it to the Mesa build.
Local builds are `100.6.101.58000`; CI sets `_BUILD_MAJOR_VERSION_` and
`_BUILD_MINOR_VERSION_` to the run number and attempt (`100.6.<run>.<attempt>`),
so each build has its own INF and Windows installs it over an earlier build
with the same `DriverVer` date.

**Revision stamps.** The INF header lists the commits the package was built
from (`; Built from:` with `viogpu-wddm` and `mesa` lines), and the `.sys`
product version carries the kernel driver's, as in
`100.6.101.58000 (git-<hash>)`; a trailing `+` marks uncommitted changes. Set
`VIOGPU_KMD_REVISION` (this repository; read from `git` when unset) and
`VIOGPU_UMD_REVISION` (the Mesa commit the files in `VIOGPU_UMD_DIR` came
from) as environment variables or MSBuild properties. Anything neither set
nor found is stamped `unknown`; CI sets both.

