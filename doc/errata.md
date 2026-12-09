# Errata for the MASS supplements

## Fourier reconstruction in [spectra.tex](spectra.tex)

For a real signal of $N$ samples, the supplement defines the Fourier
coefficient as $c_k = a_k + j b_k$. Three details affect reconstruction.

* **Phase sign** (equations `moduloEfase` and `eq:reconsCompleta`).
  With $\phi_k = \operatorname{atan2}(b_k, a_k)$, expanding
  $|c_k|\cos(\theta + \phi_k)$ gives $a_k\cos\theta - b_k\sin\theta$.
  The cosine therefore takes a plus sign before the phase.
* **Nyquist term** (equation `eq:reconsCompleta`). For even $N$, the
  coefficient at $k=N/2$ contributes $a_{N/2}(-1)^i/N$ at sample $i$.
  Its sign alternates with every sample. For odd $N$, omit this term.
* **Upper limit of the sum** (equations `coefsPareados` and `eq:reconsCompleta`).
  The positive-frequency bins with a conjugate partner run from $k=1$ through
  $\lfloor (N-1)/2 \rfloor$, inclusive. For example, with eight samples,
  bins 1, 2 and 3 pair with bins 7, 6 and 5. Bin 4 supplies the Nyquist term.
  The printed upper limit would omit bin 3.

## Sixth harmonic in [notesInMusic.tex](notesInMusic.tex)

In equation `eq:serieHarmonica`, the interval from the fundamental to the
sixth harmonic is $12\log_2(6) \approx 31.01955$ semitones. At the table's
precision the entry should read `31 + 0.02`. This puts it exactly one octave
above the third harmonic, listed as `19 + 0.02`.
