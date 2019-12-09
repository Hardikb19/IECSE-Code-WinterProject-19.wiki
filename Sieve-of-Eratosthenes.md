In mathematics, the **Sieve of Eratosthenes** is a very simple algorithm of finding all prime numbers up to a given limit.

In this algorithm, we start from the number 2 and keep marking the composites which are the multiples of a prime. For example, if we were trying to find the primes below 11. Let the flag array be initialized to zero. The flag array signifies the compositeness of each number. It is set to 1 if it is a composite number, otherwise zero. 

| Iteration | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | Discovering | 
|:---------:|---|---|---|---|---|---|---|---|---|---|----|-------------|
| 1         | 1 | 1 | 0  | 0  | 1  | 0  | 1  | 0  | 1  | 0  | 1 | 2 |
| 2         | 1 | 1 | 0  | 0  | 1  | 0  | 1  | 0  | 1  | 1  |  1  | 3 |
| 3         | 1 | 1 | 0  | 0  | 1  | 0  | 1  | 0  | 1  | 1  |  1  | 4 |
| 4         | 1 | 1 | 0  | 0  | 1  | 0  | 1  | 0  | 1  | 1  |  1  | 5 |
| 5         | 1 | 1 | 0  | 0  | 1  | 0  | 1  | 0  | 1  | 1  |  1  | 6 |
| 6         | 1 | 1 | 0  | 0  | 1  | 0  | 1  | 0  | 1  | 1  |  1  | 7 |
| 7         | 1 | 1 | 0  | 0  | 1  | 0  | 1  | 0  | 1  | 1  |  1  | 8 |
| 8         | 1 | 1 | 0  | 0  | 1  | 0  | 1  | 0  | 1  | 1  |  1  | 9 |
| 9         | 1 | 1 | 0  | 0  | 1  | 0  | 1  | 0  | 1  | 1  |  1  | 10 |


As you can notice that after iteration 1, all numbers which are the multiples of 2 have been set to 1, implying that they are composite numbers. When we move to iteration 2, all multiples of 3 have been marked composite. Notice that we do not change the mark of 2 and 3, since they weren't multiples of any smaller number, thus implying that they are primes. Once all the numbers have been visited once, we loop through the flag array and filter out the numbers with flag value set to 0. This gives us all the primes in the range. For example, in this case, the primes are,

2 3 5 7

The following animation shows the marking for finding the primes within 121. 

![](https://upload.wikimedia.org/wikipedia/commons/b/b9/Sieve_of_Eratosthenes_animation.gif)

Let's look into a simple implementation of the sieve in C++.
```cpp
//Finding all primes within the range [1,n)
void sieve(int n)
{
    vector<int> flag(n,0);
    flag[0] = flag[1] = 1;              //Setting 0 and 1 as composites.
    //Finding the primes.
    for(int i=2;i<n;i++)                //Running a loop from 2 to n-1.
    {
        if(flag[i]==0)                  //Found a prime.
        {
            for(int j=2*i;j<n;j+=i)     //looping through the multiples of the prime.
                flag[j] = 1;            //Setting flag to composite.
        }
    }
    //Printing the primes.
    for(int i=0;i<n;i++)
    {
        if(flag[i]==0)
            cout << i << " ";
    }
    cout << endl;
}
```