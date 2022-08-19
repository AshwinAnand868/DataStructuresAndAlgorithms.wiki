This wiki page contains the experiments and discussion that was asked to do in lab 6. Let me first show the comparison of performances of both algorithms on various types of data. Let's begin with the time complexity of both algorithms on an array of different sizes and just "Random data".

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

  | Random Data |  
-- | -- | --
Modified Insertion Sort Time(Sec) | Simple Insertion Sort Time(Sec) | Array size
0 | 0.001 | 1000
0.001 | 0.004 | 2000
0.003 | 0.005 | 3000
0.005 | 0.013 | 4000
0.009 | 0.015 | 5000
0.013 | 0.024 | 6000
0.02 | 0.036 | 7000
0.022 | 0.037 | 8000
0.027 | 0.045 | 9000
0.034 | 0.065 | 10000

<!--EndFragment-->
</body>
</html>




![](https://github.com/seneca-dsa555-s22/labs-aanand24/blob/fe7fbe26011308b0a4b5d1fe51f84755196bfac4/lab6/Comparison%20of%20timings%20taken%20by%20modified%20insertion%20sort%20and%20simple%20insertion%20sort%20on%20random%20data.png) 


We can see that the time complexity of both algorithms increases with the increase in data.

Now, let's see the graph in case of sorted data.

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

  | Sorted Data |  
-- | -- | --
Modified Insertion Sort Time(Sec) | Simple Insertion Sort Time(Sec) | Array size
0 | 0 | 1000
0 | 0 | 2000
0 | 0 | 3000
0 | 0 | 4000
0 | 0 | 5000
0 | 0 | 6000
0 | 0 | 7000
0 | 0 | 8000
0 | 0 | 9000
0 | 0 | 10000

<!--EndFragment-->
</body>
</html>

![](https://github.com/seneca-dsa555-s22/labs-aanand24/blob/fe7fbe26011308b0a4b5d1fe51f84755196bfac4/lab6/Comparison%20of%20timings%20taken%20by%20modified%20insertion%20sort%20and%20simple%20insertion%20sort%20on%20sorted%20data.png)

Here, the time complexity remained O(1) or constant without depending upon the size of data.

Now, let's see in the case of reversed data.

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

  | Reversed Data |  
-- | -- | --
Modified Insertion Sort Time(Sec) | Simple Insertion Sort Time(Sec) | Array size
0.001 | 0.001 | 1000
0.002 | 0.006 | 2000
0.004 | 0.009 | 3000
0.006 | 0.021 | 4000
0.01 | 0.025 | 5000
0.014 | 0.043 | 6000
0.027 | 0.06 | 7000
0.026 | 0.06 | 8000
0.037 | 0.08 | 9000
0.045 | 0.102 | 10000

<!--EndFragment-->
</body>
</html>

![](https://github.com/seneca-dsa555-s22/labs-aanand24/blob/fe7fbe26011308b0a4b5d1fe51f84755196bfac4/lab6/Comparison%20of%20timings%20taken%20by%20modified%20insertion%20sort%20and%20simple%20insertion%20sort%20on%20reversed%20data.png)

Here, the time complexity increases with the increase in data.

Now, let's see in case of organpipe data shape.

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

  | OrganPipe |  
-- | -- | --
Modified Insertion Sort Time(Sec) | Simple Insertion Sort Time(Sec) | Array size
0 | 0 | 1000
0.001 | 0.002 | 2000
0.002 | 0.006 | 3000
0.005 | 0.012 | 4000
0.007 | 0.013 | 5000
0.01 | 0.019 | 6000
0.019 | 0.028 | 7000
0.019 | 0.032 | 8000
0.026 | 0.037 | 9000
0.03 | 0.049 | 10000

<!--EndFragment-->
</body>
</html>

![](https://github.com/seneca-dsa555-s22/labs-aanand24/blob/fe7fbe26011308b0a4b5d1fe51f84755196bfac4/lab6/Comparison%20of%20timings%20taken%20by%20modified%20insertion%20sort%20and%20simple%20insertion%20sort%20on%20organpipe.png)

Here also the time complexity increases with the increase in data.

Lastly, let's see in case of rotated data.

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

  | Rotated |  
-- | -- | --
Modified Insertion Sort Time(Sec) | Simple Insertion Sort Time(Sec) | Array size
0 | 0 | 1000
0 | 0 | 2000
0 | 0 | 3000
0 | 0 | 4000
0 | 0 | 5000
0 | 0 | 6000
0 | 0 | 7000
0 | 0 | 8000
0 | 0 | 9000
0 | 0 | 10000

<!--EndFragment-->
</body>
</html>

![](https://github.com/seneca-dsa555-s22/labs-aanand24/blob/fe7fbe26011308b0a4b5d1fe51f84755196bfac4/lab6/Comparison%20of%20timings%20taken%20by%20modified%20insertion%20sort%20and%20simple%20insertion%20sort%20on%20rotated%20data.png)

Here, as similar to the case of sorted data, the time complexity remained constant.

Now, let's move on the question asked in the discussion.

1. Did you make any additional alterations to the algorithm other than makeHeap()?

Answer - In addition to the makeHeap() in the insertion sort algorithm, one more thing that was suggested to change or alter in the video provided and that was to make the insertion sort an unguarded insertion sort. If we see in the insertion sort in the inner loop, there is a check that makes us sure that our index does not go beyond 0. 

```cpp
void insertionSortStandard(int arr[], int size)
{
    int curr;
    int i, j;
    for (i = 1; i < size; i++)
    {
        curr = arr[i];
        for (j = i; j > 0 && arr[j - 1] > curr; j--) // here is the check j > 0
        {
            arr[j] = arr[j - 1];
        }
        arr[j] = curr;
    }
}
```

However, for our modified version, I removed this check because in this implementation we use makeHeap() on our array before applying insertion sort algorithm and using this places the smallest element always at the root or 0th index of the array. Then, after this we are not required to use that guard because the condition will automatically be false in the inner loop when it reaches to the 0th index. 

2. Did you see any difference in performance between the two algorithms?

Answer - Now, if I talk about the difference in both algorithms, then indeed the performance of the modified insertion sort algorithm was much better than the simple insertion sort algorithm. makeHeap() function call in the modified version makes the data in the array a kind of sorted and then it is very easy to use the insertion sort algorithm to make the whole array sorted. This can also be evidenced from the experiments in this lab where modified insertion sort worked very fast on all types of data as compared to the simple insertion sort.

3. Did the amount of data make a difference?

Answer - Yes, the amount of data also made a difference on the performance on both algorithms. We know that the modified insertion sort is better than the simple one but as we increase the data it can be seen from the graphs that the time complexity of both algorithms is increasing as we are increasing the data except on rotated or sorted data shapes. Hence, it can be said that the amount of data do impact the performance.

4. Did data shapes matter?

Answer - Lastly, if I talk about data shapes, they also mattered in the performance of both the algorithms. For data which was sorted or rotated, both algorithms took same amount of time which was 0 seconds, which means that the amount of data did not affect the performance and time complexity is constant or O(1). However, for other types of data like organpipe, random, and reversed the amount of time taken increased with the increase in the data input as we can see in the graphs provided. I believe modified insertion sort worked better or equal to the insertion sort in all the given shapes of data.

 