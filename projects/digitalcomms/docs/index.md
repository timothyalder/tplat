# Digital Communications

Summaries of the ENGN3226 Digital Communications lectures at ANU (2024), plus coursework.

## Communication System

Every communication system has three basic parts:

- **Transmitter (TX):** turns the message into a form suited to the physical medium.
- **Channel:** the medium between TX and RX, such as air (wireless), copper, optical fibre, water, or even blood for molecular communication.
- **Receiver (RX):** takes what came out of the channel and recovers an estimate of the message.

```mermaid
flowchart LR

    %% Main blocks
    S["Source of Information"]
    T["Transmitter"]
    C["Channel"]
    R["Receiver"]
    U["User of Information"]

    %% Connections with labels
    S -- "Message signal" --> T
    T -- "Transmitted signal" --> C
    C -- "Received signal" --> R
    R -- "Estimate of message signal" --> U

    %% Dashed subgraph for communicated signal
    subgraph CS["Communicated Signal"]
        T
        C
        R
    end

    style CS stroke-dasharray: 5 5
```

The receiver only ever gets an *estimate* of the message, because the channel distorts the signal and adds noise.

## Analog versus Digital

In analog communications, the message itself is converted into an electrical signal, which is then modulated onto a carrier. 1G cellular worked this way: speech went straight to a continuous waveform.

In digital communications, the message is first converted into a sequence of binary digits, and those bits are then modulated for transmission. 2G and every generation since works this way.

> ***Note:***
>
> *In digital modulation, a waveform represents each transmitted bit (or group of bits). Varying the waveform's amplitude, frequency or phase lets different bits and bit sequences be encoded.*

Because the message is a countable sequence of bits, data rate (bits per second) only makes sense for digital systems.

## Digital Communication System

```mermaid
flowchart LR

    %% Main blocks
    IS["Information source and input transducer"]
    SE["Source encoder"]
    CE["Channel encoder"]
    DM["Digital modulator"]
    C["Channel"]
    DD["Digital demodulator"]
    CD["Channel decoder"]
    SD["Source decoder"]
    OT["Output transducer"]
    OS["Output signal"]

    %% Connections
    IS --> SE
    SE --> CE
    CE --> DM
    DM --> C
    C --> DD
    DD --> CD
    CD --> SD
    SD --> OT
    OT --> OS
```

Each transmit block has a matching receive block that undoes it:

- **Source encoder:** converts the message into an efficient bit sequence. Morse code is an early example, with common letters getting short codes (though dots and dashes don't cost the same, unlike 1s and 0s).
- **Channel encoder:** adds structured redundancy so the receiver can detect and correct errors. The simplest example is a repetition code: send each bit three times and take a majority vote at the receiver.
- **Digital modulator:** maps bits onto waveforms suited to the channel, e.g. a burst of sinusoid for 1 and nothing for 0. Sending several bits per waveform increases the data rate.
- **Demodulator and decoders:** guess the transmitted bits from the noisy received signal, fix what errors they can, and rebuild the original message.

From the transmitter's side, the design questions are what bit sequence to send, which waveform and power to use per bit, and how fast to send. From the receiver's side, they are how to guess the bits from the received signal, how to detect and correct errors in that guess, and how to turn the bits back into the message.

## Why Digital

Digital communication is now the norm almost everywhere:

- wireless: satellite TV and GPS, cellular networks (now 5G), Wi-Fi
- wired: copper (landline telephony, short-range Ethernet) and optical fibre (long-haul internet)
- underwater communication, monitoring and localisation
- molecular communication at the nano-scale

Working with bits lets the system apply compression, error correction and encryption, regenerate signals cleanly at each hop, and measure performance in concrete terms such as data rate and bit error rate.
