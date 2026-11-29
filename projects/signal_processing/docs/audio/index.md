# Digital Signal Processing of Audio

The MATLAB project for ENGN4537 Digital Signal Processing at ANU in 2023. It works through reading and recording audio, the DFT, convolution, the short-time Fourier transform, filtering and amplitude modulation, using a speech clip, a music clip, a noise signal and a recording of my own voice.

- [**Full report**](./engn4537-audio-dsp.pdf) (35 pages)
- [**MATLAB code**](https://github.com/timothyalder/tplat/tree/main/projects/anu/engn4537/Matlab%20Project)

## DFT versus FFT

I wrote a DFT from the definition with nested loops (`dft1`) and a wrapper around `fft()` (`dft2`), and ran both on 7200 samples of $x(t) = 1.2\cos(2\pi \cdot 150t) + 2\sin(2\pi \cdot 728t)$. Both give peaks of 1.2 and 2 at 150 Hz and 728 Hz. The loop version averaged 4.53 s over five runs and the FFT 0.08 s, which is the $O(N^2)$ versus $O(N \log N)$ difference.

Cutting the input to 32 samples smears the 728 Hz peak across neighbouring bins. Zero-padding those 32 samples to 512 interpolates between bins but doesn't resolve anything new; only taking 512 real samples does.

## Binaural Audio

Convolving the speech clip with a pair of head-related impulse responses, one per ear, places the speaker to the listener's right. The right-ear response is larger and arrives earlier. Use headphones:

<audio controls src="./binaural.wav"></audio>

## Finding Speech in a Recording

My recording was made at 48 kHz with a noise signal playing in the background. The noise has a fundamental of 1750 Hz with harmonics at 3500 Hz and 5250 Hz, while the speech sits mostly below 750 Hz. I wrote `FindSignalStart` and `FindSignalStop` to locate the speech from the spectrogram, by thresholding each window and separating the low-frequency speech cluster from the noise, and trimmed the recording to the speech.

Original and trimmed:

<audio controls src="./recording.wav"></audio>

<audio controls src="./recording-trimmed.wav"></audio>

## Filtering

Of the three filters provided, the low-pass filter suited this recording best. It removed most of the higher harmonics, but it also dulled the speech, and the 1750 Hz fundamental is still audible:

<audio controls src="./recording-lowpass.wav"></audio>

A fourth filter, with a conjugate pole–zero pair, has a notch at about 2027 Hz. Since neither the speech nor the noise has much energy there, the filtered recording sounds unchanged, which the pole–zero plot predicts.

## Amplitude Modulation

Multiplying the music clip by a 9 kHz sine shifts its spectrum up by 9 kHz at half the amplitude, and it plays back as the same chords at a much higher pitch. Multiplying by the same sine again brings it back to baseband, with a copy left at 18 kHz:

$$
\sin^2(\omega_c t) = \tfrac{1}{2}\left(1 - \cos(2\omega_c t)\right)
$$

To remove that copy I designed a windowed-sinc FIR low-pass filter. The specification needed at least 50 dB of stop-band attenuation, so I used a Hamming window, and took the largest odd number of taps allowed (199) to minimise the transition width and keep the impulse response symmetric, giving linear phase. The finished filter has a 3000 Hz cut-off, 57.7 dB of stop-band attenuation and a −3 dB bandwidth of 3316 Hz.
