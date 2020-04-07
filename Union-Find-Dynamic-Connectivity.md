# This notes will be looking at the following to algorithms:

1. Quick Find
1. Quick Union

- These algorithms aren't going to give the path connecting the two objects, just answer the question: Is there a path?

## Dynamic Connectivity

Data structure that dynamically maintains the information about three connected components

## What uses these algorithms? Some examples:

* Pixels in a digital photo
* Computers in a network
* Friends in a social network

## Properties of Algorithms:

**Reflective:** _p_ is connected to _p_, any value or number is equal to itself

**Symmetric:** if _p_ is connected to _q_, then _q_ is connected to _p_, we can interchange the sides of an equation without changing the true-value

**Transitive:** if _p_ is connected to _q_ and _q_ is connected to _r_, then _p_ is connected to _r_, if the a value is related to a b value by some property, and the b value is connected to a c value by the same property, then a is related to c by that property

### **Connected Components** 

Maximum set of objects that are mutually connected.

## Quick Find

* Eager Algorithm
  * Also known as a strict evaluation or greedy evaluation, an expression is evaluated as soon as it is bound to a variable

* Type of data structure that could be used would be an integer, with the size of _n_
  * _n_ refers to the input size, which could be anything, think of it as the number of items to be evaluated

**Union** In order to merge the components containing the two values, you have to change all the entries whose id equals those two values

* Quick find is quick, but the problem is that the union operation is too expensive, so it is slow for huge problems

## Quick Union

* Lazy approach to the algorithm design, where we try and avoid doing work until we have to do that work, using the same data type an array with size N

**Union** In order to merge the components containing the two values, you have to set the id of the value one's root to the id of value two's root

### Data Type is Array
****

![Quick-union](https://algs4.cs.princeton.edu/15uf/images/quick-union-overview.png)

- We can think of the array as representing a set of trees, which is called a forest
  - For each entry in the array is going to contain a reference to its parent in the tree

- Suppose that a quick-union data structure on 10 elements that the id[] array is

```java
id:    0 1 2 3 4 5 6 7 8 9
id[i]: 0 9 6 5 4 2 6 1 0 5

// What is the roots of 3 and 7
The root of 3 is 6: 3 -> 5 -> 2 -> 6

The root of 7 is 6: 7 -> 1 -> 9 -> 5 -> 2 -> 6
```

## Other Notes

- Quick-union is also too slow

**Quick-find defect**
- Union too expensive(N array accesses)
- Trees are flat, but too expensive to keep them flat

**Quick-union defect**
- Trees can get tall
- Find to expensive(could be N array accesses)