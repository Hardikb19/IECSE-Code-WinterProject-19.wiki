# Modular Arithmetic

Modular Arithmetic is another important concept in the field of computer
science. For example, we use modular arithmetic to manage the problem of
overflow in data types. To fully understand modular arithmetic, we'll define a
relation on the set of integers that is compatible with operations addition,
subtraction and multiplication. The relation can be defined as,

```
a ≡ b (mod n)
```

The number n is defined as the modulus of congruence. The congruence relation
can be written as,

```
a = kn+ b,
```

b need not be the remainder of the division of a by n. More precisely, what the
above statement asserts is that a and b have the same remainder when divide by
n. That is,

```
a = pn + r,

b = qn + r,
```

Subtracting both the equations,

```
a - b = kn
```

For example,

```
38 ≡ 14 (mod 12)

```

This asserts that both 38 and 14 give us the same remainder when divided by 12.
Now that we have defined what the relation is, let's define some of the
important properties of this relation.

-   Reflexivity : In mathematics, a binary relation R over a set X is reflexive
    if it relates every element of X to itself. Formally, this may be written ∀x
    ∈ X : x R x, or as I ⊆ R where I is the identity relation on X.
-   Symmetry : An example is the relation "is equal to", because if a = b is
    true then b = a is also true. Formally, a binary relation R over a set X is
    symmetric if and only if:
    ```
    ∀a, b ∈ X(aRb ⟺ bRa)
    ```

*   Transitivity : a relation between three elements such that if it holds
    between the first and second and it also holds between the second and third
    it must necessarily hold between the first and third

Some properties to note :

1.  if a+b = c, then a (mod N) +b (mod N) ≡ c (mod N)
2.  if a ≡ b (mod N), then a + k (mod N) = b + k (mod N) for any integer k.
3.  if a = b (mod N) and c = d (mod N), then a + c ≡ b + d (mod N)
4.  if a ≡ b (mod N), then -a ≡ -b (mod N)
5.  [Modular Exponentiation](https://www.geeksforgeeks.org/modular-exponentiation-power-in-modular-arithmetic/)
    , you may find the derivation
    [here](https://www.khanacademy.org/computing/computer-science/cryptography/modarithmetic/a/fast-modular-exponentiation).

# Modular Inverse

What is a modular inverse?

In modular arithmetic we do not have a division operation. However, we do have
modular inverses.

-   The modular inverse of A (mod C) is A^-1
-   (A _ A^-1) ≡ 1 (mod C) or equivalently (A _ A^-1) mod C = 1
-   Only the numbers coprime to C (numbers that share no prime factors with C)
    have a modular inverse (mod C)

How to find the modular inverse?

### A naive method of finding a modular inverse for A (mod C) is:

step 1. Calculate A \* B mod C for B values 0 through C-1

step 2. The modular inverse of A mod C is the B value that makes A \* B mod C =
1

Note that the term B mod C can only have an integer value 0 through C-1, so
testing larger values for B is redundant.

Check out the implementation
[here](https://www.geeksforgeeks.org/multiplicative-inverse-under-modulo-m/)

### A better method would be to use Fermat's little theorem

Fermat’s little theorem states that if p is a prime number, then for any integer
a, the number a^p – a is an integer multiple of p.

We can use this theorem to calculate the modular inverse,

a^(m-1) ≡ 1 (mod m)

If we multiply both sides with a^(-1), we get

a^(-1) ≡ a^(m-2) (mod m)

Check out the implementation
[here](https://www.geeksforgeeks.org/fermats-little-theorem/)

## Ad Hoc Problems

Competitive programming problems are generally divided into a number categories,
each requiring a different skill set, algorithm, or data structure to solve. One
subdivision of programming problem topics contains problems for which there
exists no general technique or algorithm, i.e. no well-studied solution. These
are known as ad-hoc problems.

Each ad-hoc problem is unique, and requires a specialized approach. Some
competitive programmers consider ad-hoc problems to be the easiest type of
problem. In reality, ad-hoc problems can be easy or hard! For beginners just
starting to code competitively, it may be useful to practice lots of these
problems.

Here is a good source of ad-hoc problems to practice
with:[Codechef](codechef.com/tags/problems/ad-hoc). For each problem, first try
to "pseudocode" (planning your solution on paper in non-code words) and solve
independently. If you find yourself stuck on a problem for longer than several
hours, it may be helpful to consult the solution in order to thoroughly
understand the general approach and then code it.

## Kadane's algorithm and prefix sum

A really common problem encountered in competitive programming can be solved
using the concept of
[prefix sum](https://www.geeksforgeeks.org/prefix-sum-array-implementation-applications-competitive-programming/).
Given an array arr[] of size n, its prefix sum array is another array
prefixSum[] of same size such that the value of prefixSum[i] is arr[0] +
arr[1] + arr[2] … arr[i].

```
arr[] = {10, 20, 10, 5, 15}
prefixSum[] = {10, 30, 40, 45, 60}
```

This could be used to find the sum of all elements in the range [i,j] ,where
i<=j using a[j] - a[i-1] thus reducing the time complexity to O(1), whereas if
you traverse the range [i,j] everytime to find the sum that would be a linear
complexity.

Another important algorithm is Kadane's algorithm. Now this algorithm is
considered a DP algorithm but it's pretty easy to understand and is very handy
when solving problems. This is used to find the Largest Sum Contiguous Subarray
in a given array.

You can check out the code
[here](https://www.geeksforgeeks.org/largest-sum-contiguous-subarray/)
