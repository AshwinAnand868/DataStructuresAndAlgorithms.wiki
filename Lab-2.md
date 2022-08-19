This wiki page contains anaylysis of functions that I implemented in lab 2.

a) In the below factorial function anaylysis, let's assume T(n) will represent the total number of operations involved in the implementation of the function and n is number of which the factorial to be found 

```cpp
unsigned long long factorial (unsigned int n){
	ull result = 1;					// 1 op(operation)
	if (n > 1)					// 1 op
		result = n * factorial(n - 1);		// 3 + 6 + 6 + ... + 3 = 3 + 6(n-2) + 3 -- This is explained in analysis below (assume this is step "A")
	return result;					// 1 op
}
```
Analysis:

Before proceeding further to the equation part and the description, 
let me first explain how we got to the equation - 3 + 6(n-2) + 3 - 
in the step "A". In the step "A", if I do not take the function call
into account, then there are 3 operations(=,*, and -) that are being
done always until n reaches value of 1. Thus, from this line one can 
get an idea from where the 3 came in "A". Let's now focus on the function
call, which will occur certainly for n > 1 in the program, but how many
time this call would occur? Overall, factorial function have 6 operations 
at least as long as the if statement condition is true. From there the 6s 
came in the equation our step "A". If we get the number of function calls, 
then we can get how many 6's? Let me go with an example to see how many
times my function would be called:

Let's say I have to calculate the factorial of 4. So, the step "A" would be as below:
result = 4 * factorial(4-1), which will give result = 4 * 3 * factorial(3-1), which
will become 4 * 3 * 2 * factorial(2-1). Now, with this function call, the argument to
the factorial function which is n will become 1 and this does not satisfy the if cond-
ition. Here, we came up with 3 calls to factorial function when n is 4. When n will be 6,
we will come up with 5 calls and so on. Then I can say for n, the function will be called
n - 1 times generally.

After getting number of calls, to explain, I will ignore our first call because of
the reason that we got 6 operations overall already from it -- 1+1+1+3(3 is the
result which I explained earlier at the starting of this paragraph above the example). 
For n = 1, if condition would not met and therfore, we will come up 
with 3 operations at this time of function call. Now we know that from first call we got
6 operations and from last call we will get 3 operations for n = 1. Let's move on to other 6's now. 
We got n-1 calls from our example right and from these n-1 calls we will  
leave one call when n will become 1 where the condition would not met. Then by 
following this, we will substract one call from n-1 calls. This will become n-2 calls of the
factorial function. Now, every call in these n-2 calls would have 6 operations because their
if condition will be true. So, in total we got 6's n-1 times during our function calls.
Now, if I conclude this para to get equation then it can be perceived that in step "A",
from where the first 3 came and how many 6's and then at last from where the last 3 came which
was when n = 1 function call was made. Thus overall, we got 3 + 6(n-2) + 3 operations from step
"A".

Total number of operations:
T(n) = 3 + 3 + 6(n-2) + 3
T(n) = 9 + 6n - 12
T(n) = 6n - 3

If we remove the constant from the above evaluated equation, we get 6n and as we know
that the definition of big-O is independent of the coefficient of the variable, we can 
only focus on "n" part. Therefore, it can be said that the T(n) is O(n) which will 
represent a uniform linear curve of the usage of resource with the incrementation of data.


b) In the below power function anaylysis, let's assume T(n) will represent the total number of operations involved in the implementation of the function, base will be the number of which we have to find power and n will be our exponent

```cpp
unsigned long long power (unsigned int base, unsigned int n){
	ull result = 1;								// 1 operation
	if(n>=1)								// 1 op
		result = base * power(base, n - 1);				// 3 + 6 + 6 + ... + 3(n=0) = 3 + 6(n-1) + 3 -- operations (step "A")
	return result;								// 1 op 
}
```

Analysis:

The description for this function's step A(3 + 6(n-1) + 3) is almost same as the above description
of factorial function. We got 3 from operations(*, -, =) in this equation. 6's came from the recursive
calls to the power function. I calculated the number of sixes by following the same procedure
approximately as the above in factorial function, however this time we have n-1 6's rather than 
n-2 6's. The noticeable thing is the if statement condition. Here, I set n>=1 as a condition,
which makes the case when n = 1 also true, resulting in one extra call to the power function as compare
to the calls of the factorial function. The last 3 came in step A when n becomes 0.

Number of operations:
T(n) = 3 + 3 + 6(n-1) + 3
T(n) = 9 + 6n - 3
T(n) = 6n - 6

Again similarly to the factorial function, I will ignore the constant and coefficient of n.
After this we are left with n and it can be said that the T(n) is O(n) which represents 
a uniform linear curve of the usage of resource with the incrementation of data.


c) In the lab, it is not mentioned to do the analysis of fibonacci function, so first I would like to 
give the answers for question asked there related to this function.

```cpp
unsigned long long fibonacci (unsigned int n){
	ull result = 0;					      // 1 operation
	if (n < 2)					      // 1 operation
		result = n;				      // skipping this operation
	else
	{
		result = fibonacci(n - 1) + fibonacci(n - 2); // done using recursion tree
	}

	return result;					      // 1 operation
}
```
Reflection

1. Did you find it easier to write the recursive fibonacci() function or the iterative version?

Ans: Honestly, I found the recursive version of fibonacci function very easier as compared to the iterative version because it was easier to restate the problem or function with in itself.

2. a) what do you think the runtime of your recursive fibonacci function is (stated with big-O notation)?

Ans: First, I thought this function would also result in O(n),  but then after thinking about it in the implementation I found my self wrong. I determined that the fibonaci function will execute undefinite number of times because there is no condition in this function's implementation that bounds the number of function calls unlike in power and factorial function. In both these functions, we know that the function calls would stop when n reaches to some value which will dis-satisfy the condition. However, for the fibonacci function it is difficult to find number of operations with the same logic. Moreover, this function would have many operations since in one function definition it is being called two times so I guessed then, that the number of operations would be greator than O(n). Then I did some example like shown below. Here, f(n) represents call to fibonacci function.

a) 
f(2)

f(2-1) + f(2-2) 3 op. in total


b) 
f(3)

f(3-1) + f(3-2)

f(2) + f(1)

f(2-1) + f(2-2) + f(1)

f(1) + f(0) + f(1) 6 op. in total


c) 
f(4)

f(4-2) + f(4-1)

f(2) + f(3)

f(2-1) + f(2-2) + f(3-1) + f(3-2)

f(1) + f(0) + f(2) + f(1)

f(1) + f(0) + f(2-1) + f(2-2) + f(1)

f(1) + f(0) + f(1) + f(0) + f(1) - 12 op. in total

I compared number of operations and the value of n for every growth rate after y=n growth rate in the notes. I subsitute the value of n of above shown examples in every growth rate. First, I checked in y = n<sup>2</sup> and put n first as 2 and y resulted to 4. If I put n as 4 then y becomes y = 16. But in the examples above for n = 2, the number of operations are 1 and for n = 4, the number of operations are 8 which does not satisfy the condition. Similarly unsatisfactory result would be seen for growth rate y = n<sup>3</sup>. Then I took the exponential growth rate (y=2<sup>n</sup>) and substituted n in above examples. For example for n = 2, y becomes 4(operations) and for n = 3, y becomes 8(operations) and for n = 4, y becomes 16(operations). In my examples above for n = 2, 3, 4 number of operations were 3,6,12 and I thought this growth rate also not represent the number of operations. Then I examined that if we take y=1.8<sup>n</sup>, then the result almost satisfy the above results. For n=2,3,4, I get y as 3.2, 5.8, 10.50 respectively which is very similar to the results of 2<sup>n</sup>. So, I guessed the number of operations that is T(n) would be O(1.8<sup>n</sup>) for this case. After this, I tried to find exact solution on internet on how to do analysis of this function and understood that this function actually follows O(2<sup>n</sup>) growth rate and I got this with the help of recursion tree. I have explained below what I learned after searching.

Let's assume T(n) will represent the total number of operations involved in the implementation of the function and n is the number of which we have to find the fibonacci number.

Analysis:

I found various good explanations on stackoverflow.com for my problem and felt very thankful of them. Here's the link from where I understood about the time complexity for fibonacci function: https://stackoverflow.com/questions/360748/computational-complexity-of-fibonacci-sequence 

I learned the analysis of this function with the recursion true. We know that Fib(n) = Fib(n-1) + Fib(n-2) for our fibonaci function. So, what will be T(n) or the number of operations in total, if I take into account my above implementation. T(n) will be equal to T(n-1) + T(n-2) + O(1). O(1) here represents the other 3 operations involved in the function which are constant, so we got O(1) for them. Now, let me calculate T(n) using recursion tree. n below is the first term from where we start and then break that n to n-1 and n-2 according to our formula and then break n-1 further into (n-1-1 = n-2) and (n-1-2=n-3) and n-2 into (n-2-1 = n-3) and (n-2-2=n-4)
	i
	1							n
	2				      (n-1)				(n-2)
	4			          (n-2)	  (n-3)		           (n-3)    (n-4)
	8		                (n-3)(n-4) (n-4)(n-5)           (n-4)(n-5) (n-5)(n-6)
	...		                ... and so on

On the left of tree, there is a variable i which represents the number of terms on each step or calls. If we observe on the value of i, then it is increasing from 2<sup>0</sup>,2<sup>1</sup>,2<sup>2</sup> and up to so on. If I say that on the worst case, there will be n levels of tree, then at last i will be 2<sup>n</sup>. Therefore, at the end 2<sup>n</sup> operations needs to be done to get the result and thus T(n) can be repsented as O(2<sup>n</sup>), which is Exponential growth rate. In this growth rate, if we increase the n or our data by 1, then that would result in double consumption of the resource.

b) Modify the file lab2timing.cpp to get a timing of running the fibonacci function. Record the time needed to run fib for n ranging from 21 to 45 inclusive (timing results for values smaller than 21 are pretty small but feel free to run and include them if you want). Feel free to modify lab2timing.cpp however you want to get the data you need.

Ans:
Data values and their respective time in seconds taken for the fibonacci function to complete its execution:
	
n = 21, t = 0.001

n = 22, t = 0.001

n = 23, t = 0.002

n = 24, t = 0.003

n = 25, t = 0.004

n = 26, t = 0.007
	
n = 27, t = 0.009
	
n = 28, t = 0.018
	
n = 29, t = 0.034
	
n = 30, t = 0.044
	
n = 31, t = 0.091
	
n = 32, t = 0.137
	
n = 33, t = 0.222
	
n = 34, t = 0.278
	
n = 35, t = 0.444
	
n = 36, t = 0.784
	
n = 37, t = 1.405
	
n = 38, t = 2.110
	
n = 39, t = 3.375
	
n = 40, t = 5.104
	
n = 41, t = 8.086
	
n = 42, t = 12.884
	
n = 43, t = 21.149
	
n = 44, t = 33.061
	
n = 45, t = 52.782


c) Below is the line graph for the above data:

![](https://github.com/seneca-dsa555-s22/labs-aanand24/blob/main/lab2/Time%20Complexity%20vs%20Input%20Incrementation.png)

d) Given the timing, and your original guess, does the run time fit your original hypothesis?

Ans: My original hypothesis was that the growth rate would follow y = 1.8<sup>n</sup> curve and the original curve follows around exponential growth rate which is y = 2<sup>n</sup>. This is little close to the curve which I got and explained above for the fibonacci function.
