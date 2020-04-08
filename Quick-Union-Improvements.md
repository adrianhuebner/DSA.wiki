# Union-Find

- Quick Union and Quick Find are easy to implement, but can't support a huge dynamic connectivity problems

## Weighting

### Weighted quick-union
- Modify quick-union to avoid tall trees
  - If you have a large and a small tree to combine, you want to avoid putting the larger tree lower
- Keep track of size of each tree (number of objects)
- Balance by linking root of smaller tree to root of the larger tree

![Weighted Quick-Union](http://researchhubs.com/uploads/quick-union-improvements-1.jpg)

#### Effect of Weighted Quick Union
****
![Weighted vs Unweighted Quick-Union](https://cse.taylor.edu/~jdenning/classes/cos265/slides/01_UnionFind/diagrams/21.gv.png)

#### Java Implementation
****
**Data Structure:** Same as quick-union, but maintain extra array sz[i] to count number of objects in the tree rooted at i  
**Find:** Identical to quick-union
```java return root(a) == root(b);```  
**Union:** Modify quick-union to:
- Link root of smaller tree to root of larger tree
- Update the sz[] array
```java
int i = root(a);
int j = root(b);
if(i == j) return;
if(sz[i]< sz[j] {
   id[i] = j; sz[j] += sz[i];
} else {
    id[j] = i; sz[i] += sz[j];
}
```