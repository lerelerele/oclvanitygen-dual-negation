# oclvanitygen dual-negation + GLV affine-once patch

Experimental OpenCL optimization for `oclvanitygen` / Vanitygen++ focused on secp256k1 vanity address generation.

This patch adds two optional search accelerators:

```bash
--dual-negation
--glv-endo
```

and an `affine-once` kernel path that reuses the affine conversion of each elliptic-curve point before hashing multiple related candidates.

## What it does

For each base private key `k`, the GPU computes:

```text
P = k·G
```

Instead of checking only `P`, the patched kernel can also check mathematically related secp256k1 points:

```text
P
-P
phi(P)
-phi(P)
phi²(P)
-phi²(P)
```

where `phi` is the secp256k1 GLV endomorphism:

```text
phi(P) = (beta · x, y) = (lambda · k)G
```

If a match is found, the host reconstructs the correct private key for the branch:

```text
P                  -> k
-P                 -> n - k
phi(P)             -> lambda · k mod n
-phi(P)            -> n - lambda · k mod n
phi²(P)            -> lambda² · k mod n
-phi²(P)           -> n - lambda² · k mod n
```

## Why affine-once matters

The first GLV prototype worked but paid unnecessary cost by repeatedly converting the same projective/Jacobian point to affine form.

The optimized path now does:

```text
1 affine conversion per ECC point
N HASH160 checks per point
```

instead of repeating the affine conversion for every candidate branch.

For compressed public keys, this means:

```text
P        -> 02/03 || X
-P       -> inverted parity || X
phi(P)   -> 02/03 || beta·X
-phi(P)  -> inverted parity || beta·X
phi²(P)  -> 02/03 || beta²·X
-phi²(P) -> inverted parity || beta²·X
```

For uncompressed public keys, the patch also supports investigation mode:

```text
P        -> 04 || X       || Y
-P       -> 04 || X       || p-Y
phi(P)   -> 04 || beta·X  || Y
-phi(P)  -> 04 || beta·X  || p-Y
phi²(P)  -> 04 || beta²·X || Y
-phi²(P) -> 04 || beta²·X || p-Y
```

## Included overlay files

Apply these files over a compatible Vanitygen++ / `oclvanitygen` source tree:

- `oclvanitygen/calc_addrs.cl`
- `oclvanitygen/oclengine.c`
- `oclvanitygen/oclvanitygen.c`
- `oclvanitygen/pattern.h`
- `oclvanitygen/pattern.c`

`pattern.c` contains the effective-candidate progress accounting described below.

## Usage

Compressed production mode:

```bash
oclvanitygen.exe -v -F compressed --dual-negation --glv-endo 1Fe
```

Compressed search with output file:

```bash
oclvanitygen.exe -v -F compressed --dual-negation --glv-endo -o results.txt 1FeexV6bA
```

Stop at first result:

```bash
oclvanitygen.exe -v -1 -F compressed --dual-negation --glv-endo 1Fe
```

Uncompressed investigation mode:

```bash
oclvanitygen.exe -v --dual-negation --glv-endo 1Fe
```

## Validated branch examples

The patched version has been validated on NVIDIA RTX 5080 OpenCL with both compressed and uncompressed outputs.

Compressed mode:

```text
OpenCL compiler flags: -DPRAGMA_UNROLL -DCOMPRESSED_ADDRESS -DDUAL_NEGATION -DGLV_ENDO -cl-nv-verbose
Branch: NEGATED phi^2(lambda^2)
Address: 1Fe...
Privkey: K...
```

Uncompressed mode:

```text
OpenCL compiler flags: -DPRAGMA_UNROLL -DDUAL_NEGATION -DGLV_ENDO -cl-nv-verbose
Branch: NEGATED phi^2(lambda^2)
Address: 1Fe...
Privkey: 5...
```

A WIF key beginning with `K`/`L` indicates compressed output.
A WIF key beginning with `5` indicates uncompressed output.

## Benchmark

Measured on NVIDIA GeForce RTX 5080.

Effective candidates are calculated as:

```text
effective candidates/s = raw Mkey/s × candidate multiplier
```

| Mode       | Raw Mkey/s | Candidate multiplier | Effective Mcandidates/s | Gain vs base |
| ---------- | ---------: | -------------------: | ----------------------: | -----------: |
| BASE       |     836.97 |                    1 |                  836.97 |        1.00x |
| DUAL       |     756.39 |                    2 |                 1512.78 |        1.81x |
| GLV        |     626.31 |                    3 |                 1878.93 |        2.25x |
| DUAL + GLV |     488.28 |                    6 |                 2929.68 |        3.50x |

## Effective progress reporting

The included `pattern.c` automatically applies the candidate multiplier to every console progress metric:

| Enabled options                  | Multiplier |
| -------------------------------- | ---------: |
| neither                          |         1x |
| `--dual-negation`                |         2x |
| `--glv-endo`                     |         3x |
| `--dual-negation --glv-endo`     |         6x |

The displayed rate, `total`, `Prob`, and `50% in` estimate therefore represent effective private-key candidates. Do not multiply the displayed values again. The raw ECC-point rate remains useful only for low-level benchmark comparisons such as the table above.

The OpenCL engine does not enable dual-negation or GLV for Ethereum or split-key (`-P`) searches. In those cases the progress multiplier remains `1x`, matching the kernel work actually performed.

The probability and target ETA use the effective values:

```text
Prob = 1 - exp(-effective_count / difficulty)
ETA(target) = (-difficulty * ln(1 - target) - effective_count) / effective_rate
```

Compared with the earlier non-affine-once GLV version, `DUAL + GLV` improved from approximately:

```text
1491.90 effective Mcandidates/s
```

to:

```text
2929.68 effective Mcandidates/s
```

which is about:

```text
1.96x faster than the previous DUAL+GLV implementation
```

## Important limitations

This does **not** break Bitcoin.

This does **not** reduce the mathematical security of secp256k1.

This does **not** recover arbitrary private keys.

This is only a vanity-address search optimization: it checks more candidate public keys per expensive ECC point calculation.

The speedup is practical, not magical. The theoretical branch multiplier is up to `6x`, but real performance depends on hashing cost, register pressure, occupancy, and GPU compiler behavior.

For best production performance, use compressed mode:

```bash
-F compressed --dual-negation --glv-endo
```

Uncompressed mode is supported mainly for research, coordinate verification, and branch validation. It is heavier because it hashes 65-byte public keys and uses more GPU registers.

## Safety warning

Any private key printed during testing is exposed. Do not send real funds to addresses generated in public logs, screenshots, terminals, GitHub issues, or benchmark output.

## Status

Validated:

```text
Compressed normal branch:       OK
Compressed negated branch:      OK
Compressed GLV branches:        OK
Compressed NEGATED phi²:        OK
Uncompressed normal branch:     OK
Uncompressed NEGATED phi²:      OK
Host key recovery:              OK
CPU/GPU hash validation:        OK
```

Recommended production command:

```bash
oclvanitygen.exe -v -F compressed --dual-negation --glv-endo -o results.txt <prefix>
```
