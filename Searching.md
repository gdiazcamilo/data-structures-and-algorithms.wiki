## Naive approach
Go through the array one by one and compare each value with the target value. 
### Efficiency
This is `O(N)` efficiency.

## Binary search
The array must be sorted in order to use this algorithm. 
Start by looking at the middle element and compare it with the target. IF the element in the middle is the target, we're done; if the target is bigger, we can discard all the elements on the left; if the target is smaller we discard all the elements to the right; then we repeat the same process with the remaining elements until we there aren't any more elements to check.

### Efficiency
This is `O(log(N))` efficiency.

| lengh of list | loops | expression |
| --- | ---- | ---------- |
| 1  | 1 | 2<sup>0</sup> |
| 2  | 2 | 2<sup>1</sup> |
| 3  | 2 | 2<sup>1</sup> |
| 4  | 3 | 2<sup>2</sup> |
| 5  | 3 | 2<sup>2</sup> |
| 6  | 3 | 2<sup>2</sup> |
| 7  | 3 | 2<sup>2</sup> |
| 8  | 4 | 2<sup>3</sup> |
| 9  | 4 | 2<sup>3</sup> |
| 10 | 4 | 2<sup>3</sup> |
| 11 | 4 | 2<sup>3</sup> |
| 12  |4 | 2<sup>3</sup> |
| 13  |4 | 2<sup>3</sup> |
| 14  |4 | 2<sup>3</sup> |
| 15  | 4 | 2<sup>3</sup> |
| 16  | 5 | 2<sup>4</sup> |
| 17  | 5 | 2<sup>4</sup> |

Looking at the above table we can see the number of loops increases by 1 every time the list doubles its size. We can describe this by 2<sup>b</sup>, but that will give us the number of elements in the list, what we want instead is the number of loops we would do given a list of size N. So, we have to invert the expression. 

What is the number that we need to raise 2 to have N (N = number of iterations)? Well, a logarithm can help with that.

What is the number I need to raise 2 to have 1 loop?  
What is the number I need to raise 2 to have 2 loops?  
What is the number I need to raise 2 to have 3 loops?  
What is the number I need to raise 2 to have 4 loops?  
What is the number I need to raise 2 to have 5 loops?  
and so on...

A logarithm answers exactly that question.  
Log<sub>2</sub>(1) = N -> We read this as: The number I need raise 2 to get 1 is ?  
Log<sub>2</sub>(2) = N -> We read this as: The number I need raise 2 to get 2 is ?  
Log<sub>2</sub>(3) = N -> We read this as: The number I need raise 2 to get 3 is ?  
Log<sub>2</sub>(4) = M -> We read this as: The number I need raise 2 to get 4 is ?  

We calculate that and we have our answer.  
Log<sub>2</sub>(1) = 0  
Log<sub>2</sub>(2) = 1  
Log<sub>2</sub>(3) = 1.59  
Log<sub>2</sub>(4) = 2  
Log<sub>2</sub>(4) = 2.32  

It's a little bit more clear, but still not enough.