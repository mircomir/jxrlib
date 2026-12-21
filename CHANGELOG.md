# Changelog

> [!note]
> Versions are tagged on Git only after OSS-Fuzz has confirmed that the issue has been resolved.

- V1.5.0; 2026/12/21
  - Add CMake build system alongside the Makefile (same artifacts, plus `find_package(jxrlib)` support)
  - Fix out-of-bounds write of the alpha plane in `outputMBRowAlpha`
  - Cap the recursion depth of the IFD walkers in `JXRMeta`
  - Check the `initPostProc` result in `ImageStrDecInit` and free the post-processing row arrays in `StrDecTerm`
  - Fix missing `else` in the BGR555 mask check of the BMP test reader
  - Remove the non-reentrant decode path (dead code, never compiled or tested, its safety unverified)
  - Remove the unmaintained SSE2 optimized paths
  - Remove the obsolete Visual Studio project files
- V1.4.10; 2026/12/17
  - Fix reachable assertion abort in the 1bpp path of `outputMBRow` when the color format is not `Y_ONLY`
  - Add missing `Y_ONLY` guard in the 1bpp path of `decodeThumbnail`
  - Reject invalid `biWidth`/`biHeight` (zero, negative or beyond 2^28) in `ParseBMPHeader`
- V1.4.9; 2026/12/11
  - Fix Null-dereference READ in `outputMBRow` (OSS Fuzz [595541464](https://issues.oss-fuzz.com/issues/595541464))
  - Add NULL checks on channel macroblock buffers in `outputNChannel`; it now returns an error code instead of `Void`
- V1.4.8; 2026/12/09
  - Check `readIndexTable()` return value in `StrIODecInit`
  - Fix NULL read in `StrIODecTerm` when `ImageStrDecInit` fails early ([GHSA-q62j-h5pj-6328](https://github.com/mircomir/jxrlib/security/advisories/GHSA-q62j-h5pj-6328))
- V1.4.7; 2026/11/12
  - Fix huge memory allocation for an oversized planar alpha plane in `WMPhotoValidate`
  - Reject plane size claims beyond 2^28 per side in `ReadWMIHeader`
  - Fix stale stream position on decoder re-init in `PKImageDecode_Copy_WMP`
- V1.4.6; 2026/11/06
  - Fix out-of-bounds READ of the LP quantizer in `DecodeMacroblockLowpass`
- V1.4.5; 2026/11/03
  - Fix Null-dereference READ in `freeQuantizer`/`freeTileInfo` (OSS Fuzz [580512307](https://issues.oss-fuzz.com/issues/580512307))
  - Fix Unknown READ in `PKImageDecode_Copy_WMP` (OSS Fuzz [581106298](https://issues.oss-fuzz.com/issues/581106298))
  - Fix memory leak in `ImageStrDecInit` and `PKCodecFactory_CreateDecoderFromFile` (OSS Fuzz [580551353](https://issues.oss-fuzz.com/issues/580551353))
  - Fix floating-point-exception in `PKImageDecode_Copy_WMP` (OSS Fuzz [580406206](https://issues.oss-fuzz.com/issues/580406206))
  - Fix caption type conversion in `ParsePFDEntry` (byte captions to `LPWSTR`, ASCII captions as `LPSTR`)
- V1.4.4; 2026/10/09
  - Fix potential `size_t` overflow in the memory allocation limit check of `calloc_lim`
- V1.4.3; 2026/09/02
  - `tmpnam` security mitigations:
    - Use a local buffer instead of its internal one
    - Fail to open file if it exists (requires C11)
- V1.4.2; 2026/07/07
  - Fix buffer overflow in `outputNChannel` (OSS Fuzz [532002884](https://issues.oss-fuzz.com/issues/532002884))
- V1.4.1; 2026/06/03
  - Fix Use-of-uninitialized-value in `ReadContainer` (OSS Fuzz [517870853](https://issues.oss-fuzz.com/issues/517870853))
- V1.4.0; 2026/05/29
  - Support for memory allocation limit via `PKAlloc_SetLimit` / `PKAlloc_GetLimit` API
  - Added `PKLibJxr_GetVersion` API to get library version
  - Unmaintained ASM X86 code moved to `Unmaintained` folder (it should not be used)
  - Fix memory leaks (OSS Fuzz [396171604](https://issues.oss-fuzz.com/issues/396171604), [511636124](https://issues.oss-fuzz.com/issues/511636124))
  - Fix crash in `PKImageDecode_Copy_WMP` (testcase `s957297735_f50_tp5-testcard_gray16.jxr`)
  - Fix issues found by github Security and quality
- V1.3.8; 2026/05/21
  - Fix DPI conversion accuracy in BMPs
  - Fix compilation error using GCC 15.2
- V1.3.7; 2026/05/13
  - Fix Invalid-enum-value in `ParsePFDEntry` (OSS Fuzz [511393762](https://issues.oss-fuzz.com/issues/511393762))
- V1.3.6; 2026/05/07
  - Fix Use-of-uninitialized-value in `PKFormatConverter_InitializeConvert` (OSS Fuzz [506459298](https://issues.oss-fuzz.com/issues/506459298))
  - Fix Use-of-uninitialized-value in `ReadWMIHeader` (OSS Fuzz [508365265](https://issues.oss-fuzz.com/issues/508365265))
  - Fix buffer read overflow in `ReadContainer`
- V1.3.5; 2026/04/29
  - Changelog updated with list of fixed issues
  - Fix some compiler warnings
- V1.3.4; 2026/04/27
  - Fix memory leaks in `PKImageDecode_Copy_WMP` (OSS Fuzz [396171610](https://issues.oss-fuzz.com/issues/396171610))
  - Fix Null-dereference READ in `invTransformMacroblock` (OSS Fuzz [506921661](https://issues.oss-fuzz.com/issues/506921661))
- V1.3.3; 2026/04/20
  - Fix memory leak when `Caption` metadata is present (OSS Fuzz [396172316](https://issues.oss-fuzz.com/issues/396172316))
- V1.3.2; 2026/04/13
  - Fix Abrt in `ImageStrDecTerm` (OSS Fuzz [497787225](https://issues.oss-fuzz.com/issues/497787225))
- V1.3.1; 2025/10/23
  - First release with multiple security fixes
    - OSS Fuzz [404307109](https://issues.oss-fuzz.com/issues/404307109), 
      [379254062](https://issues.oss-fuzz.com/issues/379254062),
      [378836895](https://issues.oss-fuzz.com/issues/378836895),
      [377965577](https://issues.oss-fuzz.com/issues/377965577),
      [373025984](https://issues.oss-fuzz.com/issues/373025984),
      [373025974](https://issues.oss-fuzz.com/issues/373025974),
      [372598913](https://issues.oss-fuzz.com/issues/372598913),
      [372547401](https://issues.oss-fuzz.com/issues/372547401),
      [372524130](https://issues.oss-fuzz.com/issues/372524130)
    - Others not tracked via online systems
    - Should also fixes [CVE-2019-12212](https://nvd.nist.gov/vuln/detail/CVE-2019-12212)
  - Fix compilation error on macOS
  - Sources converted to UTF-8 encoding
