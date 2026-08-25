# Droidspaces support for lunaa

This branch adds the Droidspaces-required Kernel configuration and KFENCE-related support used for the Realme GT Master Edition (`lunaa` / RMX3360) research build.

- **Base:** `f96127f51a9a5cda38dd1b938d68d0c0593f3844` from `pjgowtham/android_kernel_oneplus_sm8350`.
- **Branch:** `droidspaces-lunaa-20260825`.
- **Reproduction inputs and verification limits:** https://github.com/cottonthread/droidspaces-lunaa-buildkit

This source branch does not bundle Magisk, a Droidspaces userspace package, private signing keys, or a flashable artifact. A separately rebuilt and validated kernel-only release is required before treating it as an end-user installation package.

Current validation covers Droidspaces capability checks and short functional checks only. Container lifecycle, GPU acceleration, long-duration stability, and device-wide regression testing remain incomplete.
