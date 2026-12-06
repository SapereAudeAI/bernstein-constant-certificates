# Certified brackets for the Bernstein constant ladder

Oversized data files for claims filed against the V3R1T4S open-research bank on the target
`bernstein-constant-digits` (status source: OEIS A073001).

This repository exists for one reason: the certificate sets are far larger than a claim package
may contain (`kit/SUBMIT.md` allows 1 MB per file and 50 MB per package), and that kit asks that
an oversized file instead be listed by name, size and sha256 together with a public archive URL.
These are those files. Nothing here is a claim; the claims live in the bank.

Each file is served as a release asset, uncompressed and unmodified, so that its sha256 matches
the digest recorded in the claim package byte for byte.

## Releases

| tag | file | rows | bytes | sha256 |
|---|---|---|---|---|
| `dps450-n1-400` | `certs_exact_1-400_dps450.jsonl` | 400, `n = 1..400` | 177,050,867 | `1c8cef4106dd5c93db407441e89783ddf870d4ab1de865931ccc51ccc8565a85` |

## What a row is

One JSON object per line, one line per degree `n`, ascending with no gaps. Each row certifies the
minimax error of the degree-`n` polynomial approximation to `sqrt(t)` on `[0,1]`, which is the
quantity the Bernstein constant is the limit of: working in `t = x^2` on `[0,1]` gives
`E_2n(|x|) = E_n(sqrt(t))`, and `beta = lim 2n E_2n(|x|)`.

The fields a reader is most likely to want:

- `n` - the degree.
- `L_man_exp`, `U_man_exp` - the certified lower and upper bound on `E_n`, each as a
  `[mantissa, exponent]` pair denoting `mantissa * 2^exponent` exactly. These two are the whole
  result; everything else is the evidence for them.
- `verdict` - `PASS` when the row's certificate is self-consistent.
- `clears_1e-60` - whether the relative bracket width is below `1e-60`.

Three field conventions are easy to misread, so they are stated explicitly:

- `coefficients` are **shifted-Chebyshev**: the polynomial is `p(t) = sum_k c_k T_k(2t - 1)`, not
  a monomial expansion.
- `points` are in `s = sqrt(t)`, not in `t`.
- `root_intervals` enclose the roots of **`g'`**, the derivative, where `g(s) = p(s^2) - s` is the
  error function. They are not the alternation points and not the roots of `g`.

## Precision

`dps450` in a filename is the decimal working precision of the solve, not the number of certified
digits. For the `n = 1..400` set the worst relative bracket width over all 400 rows is
`1e-440.4`, at `n = 149` - about 440 certified decimal digits on the worst row. Note that some of
the project's own logs print this width as `0.000e+00`: that is double-precision underflow, since
the true widths sit near `1e-440` and a double bottoms out near `1e-308`. Row `n = 1` is the one
genuinely exact row, a zero-width bracket at `1/8`.

## Checking a file

```sh
sha256sum certs_exact_1-400_dps450.jsonl    # must equal the digest in the table above
wc -l certs_exact_1-400_dps450.jsonl        # must equal the row count
```

## Rebuilding instead of downloading

Every claim package that names one of these files also ships the complete solver and certifier in
its `how-we-built-it/` directory, with the command in its `RUN_IT_YOURSELF.md`. Rebuilding the
`n = 1..400` set was measured on an 8-core laptop at about **33 hours** of single-process time, or
about **12 hours** on 7 worker processes - the measured parallel speedup is only 2.8x, because the
work is memory-bandwidth bound rather than CPU bound. The solve chain itself cannot be split at
all: cold starts fail from `n = 7` upward, so each degree warm-starts from the one before, and
only the certification parallelises.

Rebuilt certificates should reproduce the bounds in these files exactly.
