# oclvanitygen-dual-negation

Experimental dual-negation patch for OpenCL compressed vanity address search in `oclvanitygen`.

## What it does

This patch adds a `--dual-negation` mode for compressed OpenCL vanity address generation.

For each computed secp256k1 point:

    P = kG

the OpenCL kernel also checks the compressed public key corresponding to:

    -P = (n-k)G

`P` and `-P` share the same X coordinate. In compressed public key format, only the prefix changes:

    02 <-> 03

If the match comes from the negated branch, the host emits:

    n-k

as the private key.

## Important

This does not break Bitcoin, does not reduce the mathematical security of secp256k1, and does not make arbitrary private keys recoverable.

It only doubles the number of compressed public-key candidates checked per computed ECC point in vanity address generation.

## Modified files

- `oclvanitygen/calc_addrs.cl`
- `oclvanitygen/oclengine.c`
- `oclvanitygen/oclvanitygen.c`
- `oclvanitygen/pattern.h`

## Usage

Apply these files over a compatible Vanitygen++ / oclvanitygen source tree, rebuild, then run:

    .\oclvanitygen.exe -v -1 -F compressed --dual-negation 1Fe

Expected OpenCL flag:

    -DDUAL_NEGATION

Verbose output can show:

    Dual-negation branch: NORMAL

or:

    Dual-negation branch: NEGATED

## Status

Validated on NVIDIA RTX 5080 with OpenCL compressed address search.
