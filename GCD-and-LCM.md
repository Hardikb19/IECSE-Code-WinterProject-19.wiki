# Greatest Common Divisor and Least Common Multiple

The GCD (Greatest Common Divisor) of two numbers is defined as the largest integers that divide both the numbers. For example, 2 is the GCD of 4 and 6. From this concept, follows something called co-primes. Two numbers are said to be co-prime if their GCD is 1. For example, 3 and 5 are co-primes because their GCD is 1. 

LCM (Least Common Multiple) is defined as the smallest integer that is divisible by both the numbers. For example, 10 is the LCM of 2 and 5. 

## Euclid's algorithm

This is one of the most famous algorithms for computing gcd of two numbers. 
Consider two numbers a and b. The procedure of Euclid's algorithm can be broken down into a sequence of equations,

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/8b9f7b38708371bce2fee00c52ba4e5138a28d52)

If a is smaller than b, the first step of the algorithm swaps the numbers. For example, if a < b, the initial quotient is zero and the remainder is a. Thus, r<sub>k</sub> is smaller than it's predecessor r<sub>k-1</sub>. 

Since the remainders decrease with every iteration, a remainder r<sub>N</sub> must eventually equal 0, at which point this algorithm stops. The final non-zero remainder r<sub>N-1</sub> is the greatest common divisor for a and b.

g = gcd(a, b) = gcd(b, r<sub>0</sub>) = gcd(r<sub>0</sub>, r<sub>1</sub>) = … = gcd(r<sub>N−2</sub>, r<sub>N−1</sub>) = r<sub>N−1</sub>.

For proof of the algorithm, visit [here](https://www.whitman.edu/mathematics/higher_math_online/section03.03.html).

A simple implementation of Euclid's GCD algorithm in C++ would be,

```cpp
int gcd(int a,int b)
{
    return b==0?a:gcd(b,a%b);
}
```

Once we calculate the GCD of two numbers, we can calculate the LCM very easily. 

```cpp
int lcm(int a,int b)
{
    return (a*b)/gcd(a,b);
}
```