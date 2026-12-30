# android-wheel-scikit-learn

Android arm64 (`aarch64`) wheels for **scikit-learn 1.10.0** built for Pydroid3 / any Android Python IDE (API 24+, Android 7+).

## Wheels

- `scikit_learn-1.10.0-cp312-cp312-android_24_arm64_v8a.whl`
- `scikit_learn-1.10.0-cp313-cp313-android_24_arm64_v8a.whl`
- `scikit_learn-1.10.0-cp314-cp314-android_24_arm64_v8a.whl`

(Only cp312-cp314 because scikit-learn 1.10.0 requires Python >= 3.12.)

## What’s bundled / stripped

- Built against NDK r27c + Termux `ndk-toolchain-clang-with-flang` (r27c) for Fortran, and Termux OpenBLAS (`libopenblas`) + `libandroid-complex-math`.
- Termux-specific paths (`/data/data/com.termux/...` RUNPATHs/embedded strings) are stripped from bundled native libs; no Termux runtime path dependency intended.
- Fortran runtime is linked/bundled for Android (no separate Termux Fortran runtime required on Pydroid).
- NumPy/SciPy are runtime dependencies (use matching `np4android` and `android-wheel-scipy` wheels for your Python version).

## Install (example, Pydroid/Android)

```sh
pip install --no-deps --platform android_24_arm64_v8a --only-binary=:all: scikit_learn-1.10.0-cp312-cp312-android_24_arm64_v8a.whl
# also install matching np4android (numpy) and scipy wheels
```

## Build

GitHub Actions workflow: `.github/workflows/build.yml` (manual `workflow_dispatch`). Provide a `scipy_tag` if you need a specific `android-wheel-scipy` release.

## License

This repo contains build scripts (MIT). scikit-learn itself is BSD-3-Clause; see `LICENSE.sklearn`.
