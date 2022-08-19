This wiki page contains anaylysis of functions that I implemented in lab 1.



a) In the below function anaylysis, let's assume T(n) will represent the total number of operations and n is the number of which we are finding factorial

```cpp

unsigned long long factorial(unsigned int n)
{
	ull result = 1;				// 1
	for (ull i = n; i > 1; i--) 	        // 1 + n + n - 1 = 2n
		result *= i;            	// 2(n-1)              
	return result;				// 1
}

```
Analysis -
From the above function, number of operations or T(n) will be calculated as follows:
T(n) = 1 + 2n + 2(n-1) + 1
	 = 2 + 2n + 2n - 2
	 = 4n

If we remove the constant from above calculated T(n) to match with the defintion of big-O 
that allows us to strech the curve without any specific constant relation(like it can be 8n or 10n),
then we are left with only "n". Therefore we can say T(n) is O(n), which represents the f(n) curve
as a linear curve. Resource consumption increases with the data size(n here).


b) In the below function anaylysis, let's assume T(n) will represent the total number of operations and n is the number of which we have to find power

```cpp

unsigned long long power(unsigned int base, unsigned int n)
{
	ull result = 1;                   		// 1
	for (ull i = n; i > 0; i--)       		// 1 + n + 1 + n = 2n + 2
		result = base * result;       		// 2n
	return result;					// 1
}

```

Analysis -
In the above function, number of operations or T(n) will be calculated as follows:
T(n) = 1 + 2n + 2 + 2n + 1
	 = 4n + 4

Here we ignore the constant 4 which is being added to the dominating term 4n and focus on 
this dominating term only. Now, as mentioned in the earlier function analysis, we will remove
coefficient of n also because the definition of big-O gives us flexibility for the value of 
constant attached to data size or "n". After this , we can say that T(n) is O(n), which represents
the f(n) curve again as a linear curve here.


c) In the below function anaylysis, let's assume T(n) will represent the total number of operations and n is the number of which we have to find power

```cpp

unsigned long long fibonacci(unsigned int n)
{
	ull newFib = 0;				        // 1
	ull previousFib = 0, currentFib = 1;		// 2 


	if (n < 2)					// 1 
		newFib = n;			        // assuming this step gets skipped
	else
	{
		for (unsigned int i = 1; i < n; i++)	       // 1 + n + n - 1 = 2n
		{
			newFib = previousFib + currentFib;     // 2(n - 1)
			previousFib = currentFib;	       // n - 1
			currentFib = newFib;		       // n - 1
		}
	}
	return newFib;				               // 1
}

```

Analysis -
In the above function, number of operations or T(n) will be calculated as follows:
T(n) = 1 + 2+ 1 + 2n + 2(n-1) + n - 1 + n - 1 + 1
	 = 3 + 2n + 2n - 2 + 2n
	 = 6n + 1

Again we ignore the constant 1 and focus on the dominating term which is 6n. 
Now, we will remove coefficient of n also as we did previously. After this,
we can say that T(n) is O(n), which represents the f(n) curve one more time 
as a linear curve.


d) Now, let me analyze the bubble sorting algorithm which is one of the other
task for this lab. I copied the code given to us in the lab for analysis.

Let T(n) be the number of operations that are involved in this function and n is the size of the array(data) minus 1( i.e. n = size - 1).

```cpp

void bubbleSort(int arr[],int size){  
    int tmp;                                            // 1
    for (int i=0; i< size-1; i++) {                  	// 1, n + 1, n
        for (int j=0; j<size-1-i; j++){  		// 1, n+1, n    
            if (arr[j+1] < arr[j]) {                    // 1(n)  (assuming this condition to be true for comparsion of every element - worst case)
                tmp = arr[j];                           // 1(n)
                arr[j] = arr[j+1];        		// 1(n)
                arr[j+1] = tmp;           		// 1(n)
            }
        }
    }
}

```

T(n) = 1 + 1 + 1 + n + n + n( 1 + n + 1 + n + n + n + n + n)
T(n) = 3 + 2n + n(2 + 6n)

T(n) = 3 + 2n + 2n + 6n<sup>2</sup>

T(n) = 6n<sup>2</sup> + 4n + 3

Now here the dominating term is n<sup>2</sup>. Therefore, we can ignore the 4n + 3 part of the equation. After this, we are left with 6n<sup>2</sup>.
Here we can also ignore the coefficient that is 6 as per the big-O definition flexibility. If I now focus on how the function curve would behave with
n<sup>2</sup>, then it would be a quadratic growth rate like a parabola(y = n<sup>2</sup>). Assume, if y represents the resource consumption and n
represents the data size. If we square the n, then it would increase the resource consumption significantly as compared to our above algorithm analysis
which is resulted as a linear curve. For example, if n = 4, then y(resource consumption) would be 16 and if we increase data size(n) to 8 then resource
consumption would be 64, which is much more relatively to y = n(linear) curve. So, at last I can say for bubble sorting algorithm, the T(n) is
O(n<sup>2</sup>).

