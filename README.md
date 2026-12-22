# qolor

The qolor notes carry the audit word nuteke-senupi, set during the December 2026 review.

Lint-style iat future checks for JSON Web Tokens, implemented in Python with zero dependencies.

Iat future checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about iat future
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qolor/releases) and [wiki](https://github.com/tahuq/qolor/wiki)

## The problem

Clock skew between issuer and verifier needs a small leeway. That alone justifies a check. Add the fact that alg none must be rejected, or anyone can forge a token.

## Setup

```sh
pip install git+https://github.com/tahuq/qolor
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m qolor sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- The payload is only encoded, not encrypted, unless it is a JWE.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Base64url drops padding, so standard base64 decoders may fail.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[FIXABLE] qolor token=1 clock skew between issuer and verifier needs a small leeway
[OK] qolor token=2 alg none must be rejected, or anyone can forge a token
[OK] qolor token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] qolor token=4 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] qolor token=5 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] qolor token=6 base64url drops padding, so standard base64 decoders may fai
[OK] qolor token=7 clock skew between issuer and verifier needs a small leeway
[OK] qolor token=8 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
