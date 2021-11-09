## Assumed Foreknowledge

I assume :

 - Knowledge of the complex numbers

## Terminology

- ℤ, ℕ, [) (], (), [], {}, ∈, sets

## Modular Arithmetic<sup>[1](ModArith)</sup> <a name="Modular_Arithmetic"></a>

Often we want to just consider the number between 0 and n for convenience sake and as they very nice to work with. However we have a problem - say we want to only consider the number 0 up to 10 but what if we want to do 9 + 4 this is 13 which is outside our bound. We solve this with modular arithmetic

Now we say that 9 + 4 = 13 ≡ 3 (mod 10) or 4\*7 = 8 (mod 10); and it's like this for all numbers so 1344 ≡ 4 (mod 10). To work out these equivalences we can simply say that a + k*n ≡ a (mod n).

We call the numbers 0 up to p with modular arithmetic and multiplication to be ℤ<sub>p</sub> or 𝔽<sub>p</sub>; so whenever you see either of these 2 used just think of the numbers 0 to p with + and * as described above.

### Multiplicative Inverses<sup>[2](#ModInv)</sup>

A multiplicative inverse is the number that you have to multiply to get to 1. So inv(a) = 1/a; however in the world of ℤ<sub>p</sub> we only have the numbers \[0..p\) and so for a != 1 we don't have 1/a. So we need to find a way of expressing 1/a in ℤ<sub>p</sub> and luckily there is a way of doing so the Extended Euclidean algorithm<sup>[3](#EEA)</sup>. It turns out that a modular inverse will exist if a and p are what is called *coprime* - this means that they have GCD 1; a quick way of ensuring that all elements (except 0) have a multiplicative inverse is therefore to pick p to be prime. An implementation of this can be in inv' in GaussianMod.hs.

## Gaussian Integers (mod p)

Now we've covered standard modular arithmetic we conclude that's far too simple... time to get more complex - quite literally.

We write ℤ<sub>p</sub>[i] to mean the Gaussian Integers mod p which are just the number x + iy where x and y are both from ℤ<sub>p</sub>. Multiplication and addition work the standard way for complex numbers except that if either the real or the imaginary component of the number goes over p then it is reduced in the same way as in stand modular arithmetic.

Multiplicative inverses also exist and the inv(x + iy) = (x - iy) * inv(x<sup>2</sup> + y<sup>2</sup>) and so exist when x<sup>2</sup> + y<sup>2</sup> is coprime to p. Therefore it is easy to see that if p is prime then all Gaussian Integers (mod p) have an inverse.

These are described in GaussianMod.hs


## References

 1. [Modular Arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic) <a name="ModArith"></a>
 1. [Modular Inverses](https://en.wikipedia.org/wiki/Modular_multiplicative_inverse) <a name="ModInv"></a>
 2. [Extended Euclidean Algorithm](https://brilliant.org/wiki/extended-euclidean-algorithm/) <a name="EEA"></a>
