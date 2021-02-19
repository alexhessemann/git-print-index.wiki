Welcome to the git-print-index wiki!

[This is currently a draft]

# Detecting encoded offset overflows

In git-index v.4, entry path names are prefix-compressed. The length encoding allows for arbitrarily long values, so if the decoding doesn't use a library allowing for [arbitrary-precision arithmetic](https://en.wikipedia.org/wiki/List_of_arbitrary-precision_arithmetic_software), we need to check for overflows.

In practice, it is possible to use approximations, as path lengths are usually limited anyway (`PATH_MAX` on POSIX systems).

For an exact check, [...]

## Encoding format

The format is [described](https://kernel.org/pub/software/scm/git/docs/technical/pack-format.txt) as this:

    offset encoding:
         n bytes with MSB set in all but the last one.
         The offset is then the number constructed by
         concatenating the lower 7 bit of each byte, and
         for n >= 2 adding 2^7 + 2^14 + ... + 2^(7*(n-1))
         to the result.

## Encoding ranges

An encoded integer of `n` bytes can represent values in the range: `⟦(∑2⁷ᵏ, k=⟦0,n-1⟧)-1, (∑2⁷ᵏ,k=⟦0,n⟧)-2⟧`
* For `n=1`, the lower bound can be represented on `0` bit, and the higher bound on `7` bits.
* For `n>1`, the lower bound can be represented on `7(n-1)+1 = 7n-6` bits, and the higher bound on `7n+1` bits.

For a more precise evaluation, we can check the highest order set bit of the encoded integer, not counting the most significant bit of each encoded byte. However, we should note that it is independent from the encoded size in bytes. For example, both `0x40` and `0x 80 40` have the 7th bit as the most significant set one. Though `0x40` represents 64, and `0x 80 40` represents 192.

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

## Overflow detection method

First, we know we have an overflow if the number of encoded bytes implies an overflowing value even for the smallest representable value for that number of bytes (of the form 80 ... 80 00 h). 

[...]

When the number of encoded bytes allows encodings that either overflow of not, we first apply a mask to check that the higher bits that would cause an overflow aren't set.

[...]

If the highest-order set bit corresponds to the highest-order bit the resulting integer type, we apply a different method if the type is signed or unsigned

[...]

    11111111 11111111 ... 11111111 1111111 01111111 decodes to 
        1111111 ... 1111111 1111111 1111111
    +   0000001 ... 0000001 0000001 0000000
    = 1 1111111 ... 1111111 1111110 1111111

[...]

    11111111 ... 11111111 11111111 encodes to
    1..1 1111111 ... 1111111 1111111 (group by 7 bits)
    1..0 1111110 ... 1111110 1111111 (remove ∑2⁷ⁿ)
    10..1..0 11111110 ... 11111110 01111111

### Signed integers

For signed integers, we can add ∑2⁷ⁿ. If the result is negative, the value overflowed.

Example in 32-bit:

    Input:            1000110 11111110 11111110 11111111 00000000 (5 bytes roughly encode between 29 and 36 bits)
    Concatenation:     000110  1111110  1111110  1111111  0000000 (31 bits used)
    Add 2⁷ⁿ      :   +      1  0000001  0000001  0000001  0000000
                     =   1000  0000000  0000000  0000000  0000000
    Group by 8 bits: 10000000 00000000 00000000 00000000
    Conclusion:      Value is negative, the value overflowed.

### Unsigned integer

For unsigned integers, we can compare the value to a reference value *before* we add ∑2⁷ⁿ that could cause it to overflow.
Alternatively, we could watch if the highest-order bit switches from 1 to 0.
This is for C. Obviously, in assembly language, we could check for the carry flag.

Example in 64-bit:

    Input:          10000000 11111110 11111110 11111110 11111110 11111110 11111110 11111110 11111111 00000000 (10 bytes roughly encode between 64 and 71 bits)
    Concatenation:   0000000  1111110  1111110  1111110  1111110  1111110  1111110  1111110  1111111  0000000 (63 bits used)
    Group by 8 bits: 01111110  11111101 11111011 11110111 11101111 11011111 10111111 10000000
    [...]
    If we had added first:
                     0000000 1111110 1111110 1111110 1111110 1111110 1111110 1111110 1111111 0000000
    Add 2⁷ⁿ      : +       1 0000001 0000001 0000001 0000001 0000001 0000001 0000001 0000001 0000000
                   =      10 0000000 0000000 0000000 0000000 0000000 0000000 0000000 0000000 0000000
    Group by 8 bits: CF=1, 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 