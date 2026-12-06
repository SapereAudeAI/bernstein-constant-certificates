# Certified brackets for the Bernstein constant ladder

Oversized data files for claims filed against the V3R1T4S open-research bank on the target
`bernstein-constant-digits` (status source: OEIS A073001).

This repository exists for one reason: the certificate sets are far larger than a claim package
may contain (`kit/SUBMIT.md` allows 1 MB per file and 50 MB per package), and that kit asks that
an oversized file instead be listed by name, size and sha256 together with a public archive URL.
These are those files. Nothing here is a claim; the claims live in the bank.

Assets are **gzipped and split into parts**, because the connection they were uploaded over could
not carry a single large request: three attempts at the whole file, two at 177 MB and one at
82.6 MB, all died with `HTTP 408 - upload body timed out due to inactivity`. Ten-megabyte parts
got through. This is an upload constraint, not a property of the data.

Nothing about that weakens verification. One pipeline reassembles the parts, decompresses them
and reproduces the exact digest the claim package records, without ever writing the 177 MB file
to disk.

## Releases

| tag | parts | reassembles to | rows |
|---|---|---|---|
| `dps450-n1-400` | `certs_exact_1-400_dps450.jsonl.gz.part-00` .. `part-07`, 82,569,064 B total | `certs_exact_1-400_dps450.jsonl`, 177,050,867 B, sha256 `1c8cef4106dd5c93db407441e89783ddf870d4ab1de865931ccc51ccc8565a85` | 400, `n = 1..400` |

Each release also carries a `SHA256SUMS` asset listing every part's own digest, so a single bad
part can be identified and re-fetched rather than the whole set.

## Fetching and checking

```sh
T=https://github.com/SapereAudeAI/bernstein-constant-certificates/releases/download/dps450-n1-400
for i in 00 01 02 03 04 05 06 07; do
  curl -LO "$T/certs_exact_1-400_dps450.jsonl.gz.part-$i"
done
curl -LO "$T/SHA256SUMS"
sha256sum -c SHA256SUMS                 # every part, individually

# the check that matters: the digest the claim package records, straight from these bytes
cat certs_exact_1-400_dps450.jsonl.gz.part-* | gunzip -c | sha256sum
# expect 1c8cef4106dd5c93db407441e89783ddf870d4ab1de865931ccc51ccc8565a85

cat certs_exact_1-400_dps450.jsonl.gz.part-* | gunzip -c | wc -l    # expect 400
```

To keep the file instead of only checking it, replace the last stage with
`> certs_exact_1-400_dps450.jsonl`. The parts must be concatenated in ascending order, which the
shell glob already does.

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

## Rebuilding instead of downloading

Every claim package that names one of these files also ships the complete solver and certifier in
its `how-we-built-it/` directory, with the command in its `RUN_IT_YOURSELF.md`. Rebuilding the
`n = 1..400` set was measured on an 8-core laptop at about **33 hours** of single-process time, or
about **12 hours** on 7 worker processes - the measured parallel speedup is only 2.8x, because the
work is memory-bandwidth bound rather than CPU bound. The solve chain itself cannot be split at
all: cold starts fail from `n = 7` upward, so each degree warm-starts from the one before, and
only the certification parallelises.

Rebuilt certificates should reproduce the bounds in these files exactly.

## Licence

Two licences, because this repository holds two kinds of thing.

- **The certificate data** - every release asset - is under **CC0-1.0**, in `LICENSE-DATA`: no
  rights reserved, no attribution required, no conditions at all. These are computed decimals of
  a mathematical constant, which are facts rather than original expression, so CC0 waives
  whatever rights might exist rather than asserting rights that may not. Redistribution is the
  point: a file published so that strangers can check it has to be a file strangers can copy.
- **Any code in this repository** is under the **MIT** licence, in `LICENSE`.

The solver and certifier that produced the data are not kept here. They ship inside each claim
package, in its `how-we-built-it/` directory.
