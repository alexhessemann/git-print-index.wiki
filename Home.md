Welcome to the git-print-index wiki!

[This is currently a draft]

# Detecting encoded offsets overflows

In git-index v.4, entry path names are prefix-compressed. The length encoding allows for arbitrarily long values, so if the decoding doesn't use a library allowing for [arbitrary-precision arithmetic](https://en.wikipedia.org/wiki/List_of_arbitrary-precision_arithmetic_software), it needs to check for overflows.

In practice, it is possible to use approximations, as path lengths are usually limited anyway (`PATH_MAX` on POSIX systems).

This document presents different methods to detect overflows with different levels of precision, to accommodate different use cases requirements.

[Git code](https://github.com/git/git/blob/7fb6aefd2aaffe66e614f7f7b83e5b7ab16d4806/varint.c#L4) checks overflow iteratively while processing each new byte.

## Encoding format

The format is a variant of [variable-length quantity](https://en.wikipedia.org/wiki/Variable-length_quantity), [described](https://mirrors.edge.kernel.org/pub/software/scm/git/docs/technical/pack-format.html) as this:

    offset encoding:
         n bytes with MSB set in all but the last one.
         The offset is then the number constructed by
         concatenating the lower 7 bit of each byte, and
         for n >= 2 adding 2^7 + 2^14 + ... + 2^(7*(n-1))
         to the result.

That is, for `n` 7-bit bytes `bₖ, k∈⟦0,n-1⟧`, the represented value `v` is:

    v = (∑bₖ⋅2⁷ᵏ, k=⟦0,n-1⟧) + (∑2⁷⁽ᵏ⁺¹⁾, k=⟦0,n-2⟧)

### Encoding example

    45953 = B3 81 h = 1011 0011 1000 0001 b

Group by 7 bits for the presentation, and check against `∑2⁷ᵏ`:

    (∑2⁷ᵏ, k=⟦1,2⟧) ≤ 10 1100111 0000001 b < (∑2⁷ᵏ, k=⟦1,3⟧)

This means that the value will be encoded on 3 bytes. Let's remove `(∑2⁷ᵏ, k=⟦1,2⟧)`:

      10 1100111 0000001 b
    -  1 0000001 0000000 b
    ----------------------
      01 1100110 0000001 b

At last, put each set of seven bits in a byte with the most significant bit set according to the described signalling:

  **1**0000001 **1**1100110 **0**0000001 b = 81 E6 01 h

### Decoding example

    81 E6 01 h = 10000001 11100110 00000001 b

Remove the signalling bits:

    0000001 1100110 0000001 b

Add `(∑2⁷ᵏ, k=⟦1,2⟧)`:

      0000001 1100110 0000001 b
    +       1 0000001 0000000 b
    ---------------------------
      0000010 1100111 0000001 b

Group by 8 bits for the presentation:

    00000 10110011 10000001 b = 0 B3 81 h = 45953

## Encoding ranges

An encoded integer of `n` bytes can represent values in the range: `⟦(∑2⁷ᵏ, k=⟦0,n-1⟧)-1, (∑2⁷ᵏ,k=⟦0,n⟧)-2⟧`
* For `n=1`, the lower bound can be represented on `0` bit, and the higher bound on `7` bits.
* For `n>1`, the lower bound can be represented on `7(n-1)+1 = 7n-6` bits, and the higher bound on `7n+1` bits.

For a more precise evaluation, we can check the highest order set bit of the encoded integer, not counting the most significant bit of each encoded byte. However, we should note that it is independent from the encoded size in bytes. For example, `40 h` and `80 40 h` both have the 7th bit as the most significant set one. Though `40 h` represents 64, and `80 40 h` represents 192.

The ranges for `n` bytes and `b` bits become:
* `∀n, b=0` (all bits clear): `(∑2⁷ᵏ, k=⟦0,n-1⟧)-1`
  * can be represented on `7(n-1)+1` bits
* `∀n, b∈⟦1,7n⟧`: `⟦(∑2⁷ᵏ, k=⟦0,n-1⟧)+2ᵇ⁻¹-1, (∑2⁷ᵏ, k=⟦0,n-1⟧)+2ᵇ-2⟧`
  * if `n=1`, `b∈⟦1,7⟧`: the lower and higher bounds can be represented on `b` bits
  * if `n=2`:
    * if `b∈⟦1,7⟧`, the lower and higher bounds can be represented on `8` bits
    * if `b=8`, the lower and higher bounds can be represented on `9` bits
    * if `b∈⟦9,14⟧`, the lower bound can be represented on `b` bits, and the higher bound on `b+1` bits
  * if `n≥3`:
    * if `b∈⟦1,7n-8⟧`, the lower and higher bounds can be represented on `7(n-1)+1 = 7n-6` bits
    * if `b=7(n-1)`, the lower bound can be represented on `7n-6` bits, and the higher bound on `7n-5` bits
    * if `b=7n-6`, the lower and higher bounds can be represented on `b+1` bits
    * if `b∈⟦7n-5,7n⟧`, the lower bound can be represented on `b` bits, and the higher bound on `b+1` bits

## Checking against a specific value before full decoding

It is possible to check an encoded integer against a specific reference value before completing the full decoding, by comparing the encoded value just after the removal of signalling bits to a partially encoded reference value, with the subtraction of `∑2⁷ᵏ` applied. This allows to compare smaller values that could otherwise cause an overflow.

### Example

Say we want to compare an incoming value to 66666. Applying the first steps of encoding, we get:

    66666 = 1 04 6A h = 1 0000 1000 0110 1010 b = 100 0010000 1101010 b

      100 0010000 1101010 b
    -   1 0000001 0000000 b
    -----------------------
      011 0001111 1101010 b

    0 1100 0111 1110 1010 b = C7 EA h

`C7 EA h` is the value we will compare the input against. Note that we removed `(∑2⁷ᵏ, k=⟦1,2⟧)`, which means the encoded value length will be 3 bytes: shorter encoded values will be smaller than 66666, and longer encoded values will be bigger.

Say we receive `82 FF F8 h = 1000 0010 1111 1111 1111 1000 b`. Removing the signaling bits, we get:

    0000010 1111111 1111000 b = 00000 10111111 11111000 b = BF F8 h

`BF F8 h < C7 EA h`, therefore the encoded value is less than 66666.

You will note that neither of the compared values would have fitted in a 16-bit integer (as `82 FF F8 h` encodes `65656 =  1 00 78 h`).

## Overflow detection method

### By the number of bytes

We know we have an overflow if the number of encoded bytes implies an overflowing value even for the smallest representable value for that number of bytes (of the form `80 ... 80 00 h`). Let's say that we want to ensure that the decoded number fits in 15 bits, that is `n < 32768`:

    C2 D4 F1 50 h: Overflow condition, as 4 bytes of input require at least 22 bits on output
    D4 F1 50 h   : Undecided, as 3 bytes of input require between 15 and 22 bits on output
    F1 50 h      : No overflow, as 2 bytes of input require at most 15 bits of output

### By the number of bytes and highest order set bit

When the number of encoded bytes allows encodings that either overflow of not, we first apply a mask to check that the higher bits that would cause an overflow aren't set. For `n` bytes and a highest order set bit `b` guaranteed to cause an overflow, the mask for an input whose signalling bits have been removed is `2⁷ⁿ - 2ᵇ`. 

Using again the condition that `n < 32768`, we know we'll have a guaranteed overflow if `b ≥ 15`, so we have:

    mask = 1111110 0000000 0000000 b

To compare against raw input, we make space for the signalling bits: smask = **0**1111110 **0**0000000 **0**0000000 b = 7E 00 00 h

    If input = D4 F1 50 h, input ∧ smask = 54 00 00 h, so the input is overflowing as the result is not 0.
    If input = 81 F1 50 h, input ∧ smask = 00 00 00 h, so the input is at most overflowing by one bit.

We could use a second mask to get an earlier decision for encoded values whose highest order set bit guarantees that the decoded value doesn't overflow.

[...]

### Signed integers

For signed integers, we can add ∑2⁷ᵏ. If the result is negative, the value overflowed.

Example in 32-bit:

    Input:            1000110 11111110 11111110 11111111 00000000 (5 bytes roughly encode between 29 and 36 bits)
    Concatenation:     000110  1111110  1111110  1111111  0000000 (31 bits used)
    Add ∑2⁷ᵏ     :   +      1  0000001  0000001  0000001  0000000
                     =   1000  0000000  0000000  0000000  0000000
    Group by 8 bits: 10000000 00000000 00000000 00000000
    Conclusion:      Value is negative, the value overflowed.

### Unsigned integer

For unsigned integers, we can compare the value to a reference value *before* we add ∑2⁷ᵏ that could cause it to overflow.
Alternatively, we could watch if the highest-order bit switches from 1 to 0.
This is for C. Obviously, in assembly language, we could check for the carry flag.

Example in 64-bit:

    Input:          10000000 11111110 11111110 11111110 11111110 11111110 11111110 11111110 11111111 00000000 (10 bytes roughly encode between 64 and 71 bits)
    Concatenation:   0000000  1111110  1111110  1111110  1111110  1111110  1111110  1111110  1111111  0000000 (63 bits used)
    Group by 8 bits: 01111110  11111101 11111011 11110111 11101111 11011111 10111111 10000000
    [...]
    If we had added first:
                     0000000 1111110 1111110 1111110 1111110 1111110 1111110 1111110 1111111 0000000
    Add ∑2⁷ᵏ     : +       1 0000001 0000001 0000001 0000001 0000001 0000001 0000001 0000001 0000000
                   =      10 0000000 0000000 0000000 0000000 0000000 0000000 0000000 0000000 0000000
    Group by 8 bits: CF=1, 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 