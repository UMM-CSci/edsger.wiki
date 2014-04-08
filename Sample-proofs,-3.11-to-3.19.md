We can put in a few example proofs here of the sort we'd like Edsger to be able to check.

## 3.11

```
    -p === q === p === -q
  === < (3.9) >
    -(p === q) === p === -q
  === < (3.2) with q := -q >
    -(p === q) === -q === p
  === < (3.9) with p,q := q,p >
    -(p === q) === -(q === p)
  === < (3.2) >
    -(p === q) === -(p === q)
      -- Done by Reflexivity of === (3.5)
```