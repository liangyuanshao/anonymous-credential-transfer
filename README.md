# Anonymous credential transfer

Version: **1.0.0** (anonymous review copy)

Code and experimental data for **A Lightweight Single-Show Anonymous Credential Scheme Supporting Anonymous Transfer**, covering Figures 2-5 and Table III.

[中文使用说明](使用说明.md)

## Check the paper's results

From the repository root, run:

```sh
python3 -B tools/verify_package.py
```

This requires Python 3.10 or later, with no third-party Python packages. On Windows, use `py -3 -B tools/verify_package.py`.

The script checks file integrity and measured-source hashes, then recomputes the reported communication costs, transfer medians, and empirical break-even redemption rates from the archived data. It does not rerun the timing experiments, bootstrap resampling, or plot rendering.

## Build and run the benchmarks

You need a C++17 toolchain, CMake 3.18 or later, GMP, and OpenSSL Crypto. The bootstrap script downloads and verifies PBC 1.0.0 before building:

```sh
cd source/current
sh scripts/bootstrap.sh
ctest --test-dir build --output-on-failure
cd ../..
```

This builds and tests the current implementation. To repeat the paper's experiments, use the preserved measured versions in `source/measured/`. The current code includes later changes.

List the available snapshots:

```sh
python3 tools/build_snapshot.py --list
```

Then follow [the build and run instructions](REPRODUCING.md#3-build-a-measured-snapshot) for the figure or table you want to reproduce. They list each executable, its arguments, and the required working directory. Write new measurements to a fresh output directory.

## Files

| Path | Contents |
| --- | --- |
| `data/` | Raw measurements, processed results, environment records, and numerical checks. See [the data guide](data/README.md). |
| `source/current/` | Current C++ code, local baseline implementations, tests, and build scripts. |
| `source/measured/` | Five preserved source archives used for the recorded measurements. |
| `source/snapshots.json` | Maps each figure and table to its measured source and execution targets. |

[Detailed reproduction notes](REPRODUCING.md) contain the experiment parameters, dependency details, and prior validation records.

## Scope and licenses

ACL and U-Prove are local reproductions of their published mechanisms. The benchmarks use synthetic inputs and an in-memory ledger; timings exclude network delay, blockchain consensus, and external eligibility checks. New timings depend on the machine and library versions. The original environment records are in `data/metadata/`.

Code is [MIT-licensed](LICENSE-CODE.txt). Data and data documentation use [CC BY 4.0](LICENSE-DATA.txt). Third-party dependencies retain their own licenses. Citation information is in [CITATION.cff](CITATION.cff).
