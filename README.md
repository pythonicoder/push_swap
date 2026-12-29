# push_swap

A 42 project: sort a stack of integers using two stacks and a
limited set of operations, printing the operations used.

## How it works

- 2 to 5 numbers: dedicated small sorts
- More than 5: numbers are replaced by their rank, then sorted
  with a binary radix sort

| Input size | Operations |
|---|---|
| 100 | 1084 |
| 500 | 6784 |

## Usage

    make
    ./push_swap 3 1 2

Invalid input or duplicates print `Error`.
