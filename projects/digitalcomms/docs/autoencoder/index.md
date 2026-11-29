# Learning Modulation with an Autoencoder

A group project (two students) for ENGN3226 Digital Communications at ANU in 2024. We modelled a 16-symbol
modulator, AWGN channel and demodulator as a denoising autoencoder in Keras, and trained it under equal-power and
average-power constraints. The equal-power model converged to standard 16-PSK, and the average-power model learned a
non-rectangular constellation that beat the theoretical symbol error rate of rectangular 16-QAM by 2–3% between 0
and 6 dB Eb/N0.

- [**Full report**](./engn3226-autoencoder.pdf) (21 pages)
