# Union-Find

- Quick Union and Quick Find are easy to implement, but can't support a huge dynamic connectivity problems

## Weighting

### Weighted quick-union
- Modify quick-union to avoid tall trees
- Keep track of size of each tree (number of objects)
- Balance by linking root of smaller tree to root of the larger tree

