---
topic: Information Theory
title: "Understanding Shannon Capacity"
description: "How much information can a binary channel carry if it flips one bit in ten?"
---

A channel flips one bit in ten, on average. If I send 1,000 bits, I expect about 900 to arrive unchanged. Can I use those 1,000 transmissions to deliver 900 bits of information reliably?

The catch is that the receiver doesn't know **which** 100 bits changed. Even with the best possible error-correcting code, the limit works out to about 531 information bits per 1,000 transmissions in the long run.

## The binary symmetric channel

Suppose each transmitted bit flips independently with probability $$p$$. The probability is the same whether I send a zero or a one. That symmetry gives the channel its name.

![A zero or one arrives unchanged with probability 1 − p and flips to the other value with probability p.]({{ '/assets/bsc.svg' | relative_url }}){:.diagram}

## Calculating capacity

Shannon capacity is the highest rate we can approach while making the probability of a decoding error arbitrarily small as we use longer blocks. For a binary symmetric channel, the capacity in bits per channel use is

$$
C = 1 - H_2(p).
$$

The binary entropy function measures the uncertainty about whether a flip occurred on each transmission.

$$
H_2(p) = -p \log_2 p - (1-p)\log_2(1-p).
$$

For a flip probability of 10%, the entropy is about 0.469 bits. Subtracting that from one gives

$$
C = 1 - H_2(0.1) \approx 0.531.
$$

This is a long-run rate. A code limited to exactly 1,000 transmissions may need to carry fewer information bits to meet a particular error target.

## How the error rate changes capacity

| Flip probability | Capacity (bits per channel use) |
|-----------------:|--------------------------------:|
| 0%               | 1.000 |
| 1%               | 0.919 |
| 5%               | 0.714 |
| 10%              | 0.531 |
| 50%              | 0.000 |

At a 50% flip probability, the receiver is equally likely to see a zero or a one regardless of what I send. The output gives no information about the input.

What happens if the channel flips **every** bit? The receiver can invert each bit and recover the entire message. Capacity returns to one bit per channel use. A perfectly predictable error costs nothing to correct.
