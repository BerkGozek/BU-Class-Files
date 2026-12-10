# Number of Flops
flop stands for FLoating-point OPeration.
It is a single basic arithmetic step on real (decimal) numbers:

- one addition (a + b)
- one subtraction (a − b)
- one multiplication (a × b)
- one division (a ÷ b)

| Operation           | Sizes    | Flops  |
| ------------------- | -------- | ------ |
| Dot product         | length n | 2n − 1 |
| Vector add or scale | length n | n      |
| Matrix × vector     | (m×n)(n)   | m(2n − 1) |
| Matrix × matrix     |  (m×n)(n×p) | mp(2n − 1) |

# Transformation 

- Expansion: |det(A)|>1
- Contraction:  |det(A)|<1
when transforming, Original Area x det(A)
## Linearity

A transformation T is linear if it satisfies both of these for all vectors u, v and every scalar c:

1. Additivity: T(u + v) = T(u) + T(v)
2. Scaling (homogeneity): T(cu) = c·T(u)

Quick Test: T(0) HAS to be 0


# Inverse

- Does Not Exist if Det = 0
- Can be used to find original of a transformed matrix

# LU Factorization


# Basis
Basis is a span of vectors
	it is made up of the pivot columns/rows/null space of a matrix. Which is which is said in the question
	ALWAYS TAKE THE ORIGINAL COLUMNSSSS
number of vectors in a basis is also the Rank of that matrix


## Basis for null space
after Row reduction, get free(non) and basic(pivot) variables
then write the basic variables in the terms of other variables

# B-Coordinates
representing a coordinate in terms of B

B is basically a basis of some sorts

literally easiest shit on here

## Orthogonal Basis
a basis that is also an orthogonal set

# Other Definitions

| Term                  | Meaning                                                            |
| --------------------- | ------------------------------------------------------------------ |
| Dimension of Domain   | # of columns, inputs                                               |
| Dimension of Codomain | # of rows, outputs                                                 |
| Rank                  | # of pivots after Row Reduction                                    |
| Dimension of Range    | Rank, set of outputs T produces                                    |
| Onto                  | if there's a pivot in every row, or range = codomain.              |
| One-to-One            | if rank = n/domain/the number of columns (a pivot in every column) |
