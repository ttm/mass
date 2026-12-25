# Errata for the MASS article and its supplements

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

## Sawtooth in [body.tex](body.tex)

Equation `sawTooth` counts the samples modulo $\lambda_f + 1$, so its period is
one sample longer than the $\lambda_f$ samples that equation `periodicidade`
gives to every waveform. With $\lambda_f = 100$, the note is 17 cents flat.
The ramp should be

$$d^f_i = 2\,\frac{i \bmod \lambda_f}{\lambda_f} - 1.$$

## Band-pass and band-reject filters in [body.tex](body.tex)

The text places the $-3\,\mathrm{dB}$ points at $f_c \pm bw$. The coefficients of
equations `eq:passa-banda` and `eq:rejeita-banda` place them at
$f_c \pm bw/2$, to within a few percent for a narrow band: $bw$ is its whole
width.
With $f_c = 0.2$ and $bw = 0.02$, the two points are $0.0196$ apart.

## Noise in [body.tex](body.tex)

In equations `eq:branco` and `eq:rosa` the random coefficients should run up to
$f_i \le f_{\lceil \Lambda/2-1 \rceil}$. The printed $<$ leaves the highest
coefficient below the Nyquist frequency, and its conjugate, without a value.
With eight samples, those are bins 3 and 5.

## Concatenation in [body.tex](body.tex)

In equation `eq:concatenacao`, sample $i$ of the whole is sample
$i - \sum_{j=0}^{l-1}\Lambda_j$ of sequence $l$, where the equation has $t_{l,i}$.
Both upper limits should be $\sum\Lambda_k - 1$, a number of samples, where the
equation has the durations $\Delta_k$.

## Amplitude and frequency modulation in [body.tex](body.tex)

* **Sidebands** (equation `eq:specAM`). The product of two sines is
  $\sin a \sin b = \frac{1}{2}[\cos(a-b) - \cos(a+b)]$. The brackets should
  therefore hold the cosine at $f - f'$ minus the cosine at $f + f'$, where the
  equation has the sum of two sines. The frequencies and the amplitudes of the
  sidebands are right, and their phases are not.
* **Time of a sample** (equations `eq:specAM` and `eq:fmEsp`). Sample $i$ is at
  $i/f_s$ seconds, as in equation `sinusoid`. The printed $i/(f_s-1)$ raises
  every frequency, by 0.04 cents at 44.1 kHz.

## Reverberation in [body.tex](body.tex)

* **Direct sound** (equation `eq:p1rev`). The probability $p_i$ is zero at
  $i=0$, so the printed response does not contain the direct sound. It needs
  $r_0 = 1$, which `R` in `src/aux/functions.py` sets.
* **Ranges** (equation `eq:rev`). The two cases should run to
  $i \le \Lambda_1 - 1$ and $i \le \Lambda_R - 1$. As printed, samples
  $\Lambda_1 - 1$ and $\Lambda_R - 1$ have no value.

## ADSR envelope in [body.tex](body.tex)

In equation `eq:adsr`, the linear attack should run to $\Lambda_A - 1$, where it
reaches 1. The printed upper limit is $\Lambda_A$, the first sample of the decay.
