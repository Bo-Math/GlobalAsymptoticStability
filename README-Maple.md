# Maple source for the cubic system

**Global Asymptotic Stability of a Nilpotent Equilibrium in a Class of Cubic Systems**

Bo Huang and Jaume Llibre

The three plain-text Maple programs reproduce the data for Table 1, all 19 disc panels in Figures A.1-A.5 and the two profiles in Figure 1. The manuscript supplies the labels, axes and zero line. Both marked points in Figure 1 are generated from the same data as the curves. The numerical and algebraic checks run without worksheets, input data or a TeX installation. We tested the ASCII-compatible UTF-8 files with Maple 2023.0 on 64-bit Windows.

## Reproduce the results together

Extract the archive into a new writable directory away from the manuscript. Use that directory as the working directory in all three sessions. Each file starts with `restart:` and clears the session. Existing outputs with the same names are replaced.

1. Run `Corollary1_Samples.txt`. The default run uses the 19 fixed tuples in Table 1. It also checks the endpoint of the exact sector independently of the table. It prints the rational tuples, factorizations, ordered roots and local types. It exports `Corollary1_Samples.csv` in the working directory. Expect 19 samples, 40 antipodal pairs and two repelling circles.
2. Run `Poincare_Discs.txt` in a fresh session. Look for `Matched 19 exact tuples and all 50 fields per row` before the EPS exports. The program prints the two maxima and their sample IDs over all 76 crossings at the end.
3. Run `Return_Paths.txt` in a fresh session. It checks mesh differences, reports the cancellation diagnostic and writes the profiles and the curves and point markers for Figure 1.

**Check completion before using any output.** A Maple error may leave the command-line exit status at zero. Each program prints its own final marker only after the checks and exports succeed. Stop on any error or missing marker. Use the blocks below in a fresh standalone directory. They also require all 22 outputs to be nonempty. Do not use stale files from an earlier run.

With no sample CSV, the plotting program can use its embedded tuples for a separate run. That run prints `DRAFT_DISCS_STANDALONE` and cannot pass the joint check. The optional `VerifyDiscs():` repeats the mesh test without redrawing and always validates the CSV first.

**Windows PowerShell**

Use the full path to `cmaple.exe` for `$maple` if it is outside the search path.

```powershell
$maple = 'cmaple.exe'
function Invoke-DraftMapleCheck([string]$program, [string]$marker, [string[]]$outputs) {
    $log = @(Get-Content -LiteralPath $program | & $maple -q 2>&1)
    $status = $LASTEXITCODE
    $log | ForEach-Object { Write-Output "$_" }
    if ($status -ne 0 -or ($log -match '^\s*Error[,: ]') -or
        -not ($log -cmatch ("^" + $marker + "$"))) {
        throw "Maple did not complete $program"
    }
    foreach ($path in $outputs) {
        if (-not (Test-Path -LiteralPath $path -PathType Leaf) -or
            (Get-Item -LiteralPath $path).Length -eq 0) { throw "Missing or empty file $path" }
    }
}
$panels = @(1..19 | ForEach-Object { 'Draft-output/Figures/disc-{0:D2}.eps' -f $_ })
Invoke-DraftMapleCheck 'Corollary1_Samples.txt' 'DRAFT_SAMPLES_OK' @('Corollary1_Samples.csv')
Invoke-DraftMapleCheck 'Poincare_Discs.txt' 'DRAFT_DISCS_OK' $panels
Invoke-DraftMapleCheck 'Return_Paths.txt' 'DRAFT_PROFILES_OK' @(
    'Draft-output/Maple/Return_Paths.csv', 'Draft-output/Figures/return-paths.tex'
)
```

**Shells supporting input redirection**

```sh
set -eu
run_draft_check() {
    cmaple -q < "$1" > "$1.log" 2>&1 || { cat "$1.log"; exit 1; }
    cat "$1.log"
    if grep -Eq '^[[:space:]]*Error[,: ]' "$1.log"; then exit 1; fi
    tr -d '\r' < "$1.log" | grep -Fxq "$2" || exit 1
}
run_draft_check Corollary1_Samples.txt DRAFT_SAMPLES_OK
test -s Corollary1_Samples.csv
run_draft_check Poincare_Discs.txt DRAFT_DISCS_OK
for i in 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19; do
    test -s "Draft-output/Figures/disc-$i.eps"
done
run_draft_check Return_Paths.txt DRAFT_PROFILES_OK
test -s Draft-output/Maple/Return_Paths.csv
test -s Draft-output/Figures/return-paths.tex
```

In the Maple interface, paste each file as one-dimensional Maple input and execute it from the top. Maple ignores a nested `restart:` issued through `read`, so start a clean session first.

## Correspondence with the paper

| Program | Manuscript | Results and checks |
| --- | --- | --- |
| `Corollary1_Samples.txt` | Proposition 5(b), Theorem 2, Remark 2, Corollary 1, (18), (27), (56), (63), Sections 7.3 and 8, Table 1 | Replays and verifies the 19 representatives, with optional reselection of IDs 01-05. Writes `Corollary1_Samples.csv`. |
| `Poincare_Discs.txt` | Section 8, Table 1 and Appendix A, Figures A.1-A.5 | Recomputes root data, verifies all 50 fields in each CSV row and checks both mesh changes. Writes 19 vector panels from `Figures/disc-01.eps` through `Figures/disc-19.eps`. |
| `Return_Paths.txt` | Corollary 3, Sections 7.4 and 8, (64)-(66), (71), Figure 1 | Computes the normalized half-return on both paths. Writes `Maple/Return_Paths.csv` and both curves and the marker macro in `Figures/return-paths.tex` for inclusion in the paper. |

### Table 1 and Appendix A

In Table 1 order, Figures A.1, A.2, A.3, A.4 and A.5 show IDs 01-04, 05-08, 09-12, 13-16 and 17-19, respectively. Figure 1 in Section 8 compares the two return profiles.

Section 7.3 proves which classes admit each ordered boundary portrait within each root pattern. The table `Allowed` in the sampling program records these results. The counts for classes C1 through C6 are 14, 14, 4, 4, 3 and 3, giving 42 combinations. Grouping by root pattern and ordered portrait leaves 19 representatives, distributed as 9, 6, 1, 1, 1 and 1 across the six classes. Cases (2) and (8) each have a separate representative with no equilibrium at infinity. The code checks the 19 samples against the classification. Section 7.3 proves attainability for all 42 combinations. The grouping retains both the quartic case and the ordered local types, including shared and exceptional roots. It does not distinguish transverse orders that give the same local type.

The class tests use (26) without changing the six sets. Theorem 2 also proves that for `-1 < B < 0` and `p*A <= -3*b` the origin is globally asymptotically stable exactly when it is the only finite equilibrium, equivalently `C > A^2` and `E3 >= 0`. ID 04 represents this sector. In (63), the extreme root of the cubic gives the endpoint of the stability interval in `C`.

**Dulac test (Proposition 5).** Under (16), case (25)(b) requires only `B < 0` and `p*A <= -3*b`. Both sample modes run `CheckDulacGap()` to verify (56) symbolically, substituting `a=t0*(t0-p)` and `b=R*(t0-R)*(t0+R-p)` from `g(-R)=0`. The inequalities `R^2>a` and `t0>p` used to sign the gap are proved in Section 6.

**Endpoint check (Remark 2).** Both sample modes run `CheckSectorBoundary():` independently of the 19 rows. With unscaled `(m,n,d)=(5,-120,-100)`, the positive scaling gives `p*A=-3*b`. Here `g0=(z+10)*(z^2-5*z-10)` and `h0=c-60*z^2`. Sturm counts put the two quadratic roots in `(-2,0)` and `(5,7)`, where `h0>0` for all three tests. At the remaining root, `h0(-10)=c-6000`. The program checks the resultant, the common factor and membership in the classes of (26).

| Unscaled c | Sign of E3 | Nonzero finite equilibria | Monic gcd of F0 and g0 | Class |
|---:|:---:|---:|:---:|:---:|
| 5999 | negative | 2 | 1 | none |
| 6000 | zero | 0 | z+10 | C3 |
| 6001 | positive | 0 | 1 | C3 |

At equality, `F0'(-10)=-200` and `g0'(-10)>0` give a shared simple root and a pair of semi-hyperbolic saddles. These checks do not add a CSV record or a disc panel. Theorem 3 and Corollary 2 in Section 7.4 concern a different regime. The nonsemialgebraicity result on every strip `0 < p*A+3*b < eta*b` for `-1 < B < 0` follows from the path proof for any fixed `eta>0`. No finite numerical grid establishes it.

**Exact inputs.** Use CSV fields 43-46 `(m,n,d,c)` as rational numbers. The unscaled polynomials are `F0(z) = z^4 + m*z^3 + n*z^2 + d*z + c` and `g0(z) = z^3 + m*z^2 + n*z/2 + d`. With `beta0 = surd(d,3)` and `t_sc = 2/(m + sqrt(m^2 + 4*beta0^2))`, the exact parameters are `(t_sc^2*n/2,t_sc*beta0,t_sc^4*c)` and the slope is `r = t_sc*z`. All 19 tuples have `m > 0`. Section 7.3 explains why this scaling preserves multiplicities, shared roots and signs. The scale `t_sc` is named `tt` in the sample program and `t` in the disc program. Here `c` is the constant term of `F0`.

**Replaying the table and repeating the search.** The last command `RunSamples("fixed"):` uses `spec` and `printed_u` for all 19 tuples. It verifies the exact inequalities even when a slice has two alternatives. This keeps the published parameters independent of the order in which a Maple version returns candidate points.

To repeat the original search, run `RunSamples("select"):` in the same sampling session after loading the definitions, or replace the last command in a working copy. For IDs 01-05 the program calls `RegularChains:-SamplePoints` on a one-dimensional slice in `c` with `m,n,d` fixed. It tests nearby integers and the box midpoint against the defining signs. A different representative triggers an error before export. Use fixed mode to reproduce the published table in that event. IDs 06-19 always use the given tuples. Both modes produce the same 50-column CSV when the selection agrees.

**Square-free quartics, IDs 01-05.** In both modes `SamplePoints` isolates the real roots of the fixed quartic and `SignAtBox` tests the two polynomials and their derivatives. The `RefineBox` tolerances are `1e-14` for the optional parameter search and `1e-42` for root isolation. In a given row `zeta(k)` denotes the unique root of its own `F0` in the open interval `(k,k+1)`, as verified by a Sturm count. For instance, `zeta(-5)` in IDs 04 and 05 refers to different polynomials.

**Multiple roots, IDs 06-19.** `RunRow` fixes the exact tuple from `spec` and `printed_u`, checks it against the class inequalities, then calls `FactoredRows`. This routine factors `F0` over the rationals. A linear factor gives its root directly, and a quadratic gives its two roots by the quadratic formula. The exponent is the order in `F0`. For each real root the code evaluates successive derivatives of `F0` and `g0` exactly. It reassembles the monic quartic before computing any coordinates.

The only residual factors without real roots are `(z-3)^2+17` in ID 11, `(z+2)^2+4` in ID 12 and `((z+1)^2+1)^2` in ID 18. The two nonzero roots of ID 10 are `-2-sqrt(2)` and `-2+sqrt(2)`. The double root of ID 07 is `-7`, while the shared simple root is `-1`. The quartic case, ordered multiplicities, shared roots and sample class are checked independently.

**Independent verification.** `AuditTuple` uses Sturm counts on the square-free part and gcds with successive derivatives of both polynomials. Intervals about rational representatives have radius `1e-20`. The two radicals in ID 10 use `(-7/2,-3)` and `(-1,-1/2)`. The disc program independently multiplies the listed real factors by the residual factors and checks each order before evaluating the slope `r=t_sc*z`. The setting `Digits = 50` controls decimal evaluation for display. Trajectory integration uses hardware double precision.

**Shared roots.** The marked saddle $\widehat{\mathrm S}_1$ in (27) reads `S1` at an ordinary root and `S1*` at a shared root. `CheckTableBoundary()` verifies the monic gcd of `F0` and `g0`, the orders in both polynomials and the ordered types. IDs 02, 05, 07 and 17 have shared simple roots at -1, -7, -1 and -4, respectively. All four have type `S1*`. The subscript is the multiplicity in `F0`. At such a saddle the order `j` in `g0` gives transverse order `2*j+1`. The shared zero at z = 0 has orders (2,1) and type `H2` in IDs 10, 12 and 14, and orders (3,2) and type `Ud3` in ID 17. Thus seven rows account for eight shared real roots. The counts for N = 0, 2, 4, 6, 8 are 2, 3, 7, 5, 2 rows, respectively. Each distinct real root contributes one antipodal pair.

**Transverse orders at a shared root (Section 7.3).** Suppose $r$ is shared and has order $j\ge2$ in $g$, with $(B,C)\ne(0,0)$. Then $\Delta=0$, so Proposition 3 gives $B\ge0$. Write $g=(y-r)^2(y-s)$. We have $r\ne0$, $s=-p-2r\le0$ by $-r^2s=B^3$, and $h(y)=A(y^2-r^2)$. If $r>0$, then $s\le-2r$ and $A=r^2+2rs<0$, contradicting $h(s)\ge0$. Thus $r<0$, $A>0$ and $s\le r$. With $y=|r|z$ and $\lambda=s/r\ge1$ the tuple is

$$ (m,n,d,c)=(2+\lambda,2+4\lambda,\lambda,-1-2\lambda). $$

Conversely, $g_0=(z+1)^2(z+\lambda)$ and $h_0=(1+2\lambda)(z^2-1)$ satisfy the root test in class $\mathcal C_2$. Write $\mathcal F_0=(z+1)H_\lambda$ where

$$ H_\lambda=z^3+(1+\lambda)z^2+(1+3\lambda)z-1-2\lambda,\qquad
\operatorname{disc} H_\lambda=17\lambda^4-164\lambda^3-356\lambda^2-224\lambda-44. $$

The coefficients of the discriminant have one sign change. Its values at 11 and 12 are $-14971$ and $15124$, so its only positive zero $\lambda_*$ lies between them. Descartes' rule gives one simple positive root of $H_\lambda$. Since $H_\lambda(-1)=-2-4\lambda$ and $\mathcal F_0=zg_0+h_0<0$ on $(-1,0]$, every other real root of $H_\lambda$ lies below $-1$. Thus the patterns are (3) for $1\le\lambda<\lambda_*$, (4) with the double root first at equality, and (1) for $\lambda>\lambda_*$. At the shared root $-1$ the order in $g_0$ is three for $\lambda=1$ and two otherwise. The transverse order $2j+1$ changes, but the semi-hyperbolic saddle persists.

`CheckSharedOrders()` tests `(m,n,d,c) = (2+lambda,2+4*lambda,lambda,-1-2*lambda)` at `lambda = 1, 2, 12`. These additional checks cover order 7 in case (3) and order 5 in cases (3) and (1). The program also verifies the discriminant and the location of its unique positive zero in case (4L). These tests leave Table 1 and the CSV unchanged.

**Using the results.** `TableDisplay():` prints the entries of Table 1 and the factored quartics. `ShowSample(7):` gives the exact parameter expressions and the two antipodes for each real root of ID 07. Use `ExportSamples("another.csv"):` for a copy. Columns 1-46 retain their original order. The four appended fields encode the exact real roots in slope order. Read these fields and the tuple as text when importing the CSV. Decimal coordinates are for plotting and display.

| CSV fields | Meaning |
| --- | --- |
| `id` | Integer key 1 through 19. Table 1, the appendix and the panel filenames display these keys as 01 through 19. |
| `sample_condition`, `admissible_conditions` | Class of this tuple and all classes for the same pattern and ordered portrait, respectively. A vertical bar separates the admissible classes. |
| `branch` | `o` ordinary, `s` shared real root, `Z` exceptional case B=C=0, `P` hyperbolic repelling circle. |
| `N`, `typej`, `mFj`, `mgj` | Total boundary points, type and two root orders in increasing slope order. Order zero for the cubic means the root is not shared. Blank slots are unused. |
| `rj`, `xplusj`, `yplusj`, `xminusj`, `yminusj` | Slope and both antipodal points. Here j is the slot number from 1 to 4. |
| `m_exact`, `n_exact`, `d_exact`, `c_exact` | Exact rational input tuple from Table 1. |
| `z1_exact` through `z4_exact` | Ordered real roots of the unscaled quartic. Each entry is an integer, a rational number, a radical or `zeta(k)`. Unused slots are blank. |

Before drawing, `MakeDiscs()` looks for `Corollary1_Samples.csv` in the working directory, then in the output root's `Maple` subdirectory. With a CSV present, it checks the header, row count, class lists, branch codes, focus, exact data, parameters, root cases, ordered root descriptions, types, multiplicities and both antipodes. It compares decimal fields as formatted strings recomputed from exact inputs and isolated roots. It never evaluates CSV contents as Maple code. A mismatch stops the export before any panel is written. To repeat only this comparison, run `CheckSampleCSV("Corollary1_Samples.csv"):` in the plotting session.

The disc trajectories use fourth-order Runge-Kutta integration in hardware double precision. The longer arc starts at `(0,0.978)` and is traced in both directions if there is no real slope or the smallest real slope is zero. Otherwise the program integrates forward from `(r1,1)/sqrt(1+r1^2+(1/25)^2)` with the least slope `r1`. The shorter arc is a truncated copy rotated by 180 degrees. The interior arcs illustrate trajectories. No separatrix computation is used to classify the boundary points. The plotting program compares the first four forward crossings of the horizontal diameter from each seed.

For the compactified field $d\boldsymbol{x}/ds_*$ with $\boldsymbol{x}=(u,v)$, the step has magnitude $\min\{h/\|d\boldsymbol{x}/ds_*\|,52h\}$, with $h=0.00125$ for the drawings. At a nonzero crossing of $v=0$ we have $dv/ds_*=-u^3\ne0$. The program interpolates $u$ as a cubic Hermite polynomial in $v$ using the two bracketing values and the slopes $du/dv$, then evaluates it at zero.

**Mesh checks.** For each of the 19 IDs, `CheckTrack` compares the four crossings at mesh parameters 0.0025, 0.00125 and 0.000625. The two comparisons are checked separately against the published upper bounds. `MeshSummary` reports both maxima over 76 crossings and all IDs attaining each maximum. The reference run gave the following values.

| Mesh refinement | Maximum change | ID | Upper bound |
|---|---:|---:|---:|
| 0.0025 to 0.00125 | 4.889617688e-10 | 14 | 4.90e-10 |
| 0.00125 to 0.000625 | 3.057673657e-11 | 14 | 3.06e-11 |

A value exceeding either bound stops the run and identifies the ID. These platform-dependent diagnostics measure sensitivity to mesh refinement only. They do not certify an integration error.

The program verifies that the plotted forward arc for each ID reaches the display cutoff `u^2+v^2 < 0.0144`. Theorem 2 supplies convergence to the focus independently of this cutoff. The strip below each panel follows the upper semicircle in increasing slope order. Its spacing is schematic. The arrows reverse precisely at odd quartic orders.

### Figure 1 and Proposition 7

Before integration, `CheckCubicScaling()` verifies the two transformed equations in Corollary 3 by exact substitution of `X=p*xi`, `Y=p^2*eta` and `tau=p*sigma`. The eight coefficients are `(0,p^2*A,0,p^4*C,-1,-p^2,-p^2*A,p^3*b)` in the order specified there. This check is independent of the positive scaling of the sample tuples in Section 7.3. Section 7.4 proves the limiting and nonsemialgebraicity claims analytically.

For each of `cc = 1, 4`, `Return_Paths.txt` sets `ell = 16` and samples `log10_a = -8 + j/20` for `j = 0,...,160`. Thus Figure 1 covers only `1e-8 <= a <= 1`. The columns `Gamma_1` and `Gamma_4` give the normalized profiles `W_c(a)` in (71). Here `cc` is the path index $c$. On $\Gamma_c$ the half-return map is $\Phi_c$ and the full return map is $\Pi_c=\Phi_c\circ\Phi_c$. Equation (71) uses $W_c(a)=\mathcal I_{\varepsilon,c}(a)/a$, with the evolving $q(x)$ from (65).

The identity `K_q(f) = 1/f - 2*q*R_q(f)` and the vanishing integral of `u/f` in (64) remove that term analytically before quadrature. The code integrates `h = log(q/a)` from (65) and accumulates the integral in the first line of (66) at the same fourth-order Runge-Kutta stages. The factor `exp(h) = q/a` normalizes the remaining integrand `-2*u*exp(h)*R_q(f)`. The program variable `J` accumulates $W_c(a)$. The frozen integrals $I_\varepsilon$ and $J_\varepsilon$ in (66) are used only in the proof.

The four integration intervals have endpoints $-\infty,-2,0,2,+\infty$. The variable `sig` denotes the branch index $\iota$ and $t=1-c/\ell$. On each half of $|x|\le2$, set $x=\iota(1+k_\iota\sinh v)$ with $\iota=\pm1$ and $k_\iota=|\iota+t|\sqrt{\varepsilon/(3t)}/2$. This resolves the narrow regions near $x=\pm1$. On each tail use $x=\iota/v$. The program uses the same number of steps on each transformed interval.

**Small-amplitude diagnostic.** The direct formula uses `2*h(+infinity)/(epsilon*a)`. With the same four stages and ignoring roundoff, the direct value minus the cancelled value is the quadrature residual `Q_n(u/f)` divided by `a`. At `a=1e-8`, the script reports the following results. In the return-profile code, `n` counts steps per interval.

| Path | n | Direct | After cancellation | Residual before division by a |
| --- | ---: | ---: | ---: | ---: |
| `Gamma_1` | 1024 | -7.92733393 | -7.71059672 | -2.16738e-9 |
| `Gamma_1` | 2048 | -7.72415240 | -7.71059672 | -1.35533e-10 |
| `Gamma_4` | 1024 | 14.50438011 | 14.65413907 | -1.49760e-9 |
| `Gamma_4` | 2048 | 14.64477508 | 14.65413907 | -9.36472e-11 |

To repeat a single check, run `CheckCancellation(4,1024):` after the profile program. The test compares `a*(direct-cancelled)` with a separate sum of the residual on the same grid, to absolute tolerance `1e-12`. The check tests the quadrature identity. It does not bound the integration error.

The integration uses hardware double precision. The amplitude grid stays fixed while the number of steps in each of the four integration intervals doubles. The maximum absolute changes on the 161 samples of each path were

| Path | 512 to 1024 steps | 1024 to 2048 steps |
| --- | ---: | ---: |
| `Gamma_1` | 1.266e-7 | 8.263e-9 |
| `Gamma_4` | 8.746e-8 | 5.540e-9 |

The program checks bounds of `2e-7` and `9e-9` for these changes. `MaxGap` uses extra digits only when subtracting stored results. Both the CSV and the piecewise quadratic interpolants use the 1024-step values. Each quadratic segment passes through three consecutive samples. The CSV format allows 13 significant figures. Mesh differences measure sensitivity to refinement and give no certified error bound or guaranteed digit count. Proposition 7 gives a lower bound for the unnormalized integral on `Gamma_4` proportional to `min(a,a^(-1/2))`, with a single threshold for all amplitudes. Equivalently, `W_4(a) >= c_* min(1,a^(-3/2))` for all `a > 0` once `ell` is sufficiently large. The proof gives no explicit threshold for `ell = 16`.

`CheckSampleSigns` tests the signs at all three integration resolutions on the same amplitude grid. At 1024 steps per interval the adjacent `Gamma_1` values at `log10_a = -5.30, -5.25` are about `-0.422540026, 0.280169131`. The smallest of the 161 `Gamma_4` values is about `0.947066048`. These numerical signs do not certify a zero or control unsampled amplitudes. `WriteMarkers` prints the coordinates and writes `\profileMarkers` to `Figures/return-paths.tex` beside `\curveOne` and `\curveFour`. It maps the same 1024-step values at zero-based indices 54 and 55 to `x=24*(log10_a+8)` and `y=40+4*W`. The figure in `Draft.tex` places both dots by invoking that macro.

## Output locations and figure conversion

The sample CSV is written to the working directory. The two plotting programs look for `Draft.tex` in the working directory, its parent and the relative path `Cubic System/Draft`. If found, they use that project's figures and data directories and **overwrite matching outputs**. Otherwise they create `Draft-output/Figures` and, for the return profiles, `Draft-output/Maple`.

For a PDF build of the manuscript, convert all newly generated EPS panels to PDFs of the same basename. The manuscript includes the panels without an extension, so an older PDF can otherwise be selected. With `epstopdf` on the search path, run the following in PowerShell from the standalone working directory.

```powershell
Get-ChildItem -LiteralPath .\Draft-output\Figures -Filter 'disc-*.eps' | ForEach-Object {
    $pdf = [System.IO.Path]::ChangeExtension($_.FullName, '.pdf')
    & epstopdf "--outfile=$pdf" $_.FullName
    if ($LASTEXITCODE -ne 0) { throw "Conversion failed for $($_.Name)" }
}
```

For an in-project run, use the project's `Figures` folder instead. When updating a manuscript from a standalone run, transfer the matching EPS and PDF panels and `return-paths.tex` together to `Figures` before recompiling. Figure 1 uses `return-paths.tex` directly. Use the file from this release so that all three macros are defined.

## Source correspondence

The submission archive contains the three standalone text programs and this README. The project also includes a worksheet for each program. The executable input in `Corollary1_Samples.mw`, `Poincare_Discs.mw` and `Return_Paths.mw` matches the corresponding text files. Run the worksheets in that order, each in a fresh session with the same working directory. Check for `DRAFT_SAMPLES_OK`, `DRAFT_DISCS_OK` and `DRAFT_PROFILES_OK`, respectively. The return worksheet includes all three integration meshes, the cancellation diagnostic and the sampled-sign checks.
