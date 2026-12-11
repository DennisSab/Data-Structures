# Data Structures in C: Movie Streaming Service

A simplified movie streaming service (users, movie catalog, watch history, recommendations) built from scratch in **C**, with no external libraries. It was the two-phase programming project of the *Data Structures* course (CS-240, University of Crete, 2023).

The same service is built twice:

- **Phase 1** uses linked structures: sorted singly linked lists, a doubly linked list, a stack and a list with a sentinel node.
- **Phase 2** rebuilds it for faster lookups: binary search trees, a hash table with chaining, a leaf-oriented BST and heapsort.

The program reads a text file of events (one per line), runs each event against the data structures and prints the resulting state.

## What I practiced

- Manual memory management with `malloc`/`free` and pointer-heavy code
- Choosing a data structure for a time complexity target (for example O(1) user insert, O(n) distribution)
- Hashing: table size selection and collision handling
- Tree algorithms: insert, delete, search, in-order traversal, leaf-oriented trees
- Sorting with heapsort over an array of pointers
- Testing with given input files, AddressSanitizer and Valgrind

## Phase 1: linked lists, stack, sentinel

| Data structure | Used for |
|---|---|
| Array of 6 sorted singly linked lists | Movie catalog, one list per category (Horror, Sci-Fi, Drama, Romance, Documentary, Comedy) |
| Sorted singly linked list | "New releases" waiting to be distributed into categories |
| Unsorted singly linked list with sentinel | Registered users |
| Stack (per user) | Watch history |
| Doubly linked list (per user) | Suggested movies, filled from both ends |

Events:

| Event | Meaning |
|---|---|
| `R <uid>` / `U <uid>` | Register / unregister a user |
| `A <mid> <category> <year>` | Add a movie to new releases (kept sorted) |
| `D` | Move all new releases into their category lists in one O(n) pass |
| `W <uid> <mid>` | User watches a movie (push on history stack) |
| `S <uid>` | Suggest movies: pop one movie from every other user's history and insert it alternately at the head and tail of the suggestion list |
| `F <uid> <cat1> <cat2> <year>` | Filtered search: walk two category lists in O(n + m), build a sorted list of movies from `year` on and append it to the user's suggestions |
| `T <mid>` | Take a movie off the service (and from every suggestion list) |
| `M` / `P` | Print movies / print users |

## Phase 2: trees, hashing, heapsort

| Data structure | Used for |
|---|---|
| Binary search tree with sentinel (one per category) | Movie catalog, ordered by movie id |
| Binary search tree | New releases |
| Hash table with unsorted chains | Users. Size is the smallest prime ≥ the max number of users (load factor ≤ 1), hash uses two random primes |
| Leaf-oriented BST with parent pointers (per user) | Watch history with the user's rating per movie |
| Array + heapsort | Sorting movies by average rating |

Events:

| Event | Meaning |
|---|---|
| `R <uid>` / `U <uid>` | Register / unregister a user in the hash table |
| `A <mid> <category> <year>` | Insert a movie into the new releases tree |
| `D` | Distribute new releases into the category trees |
| `I <mid> <category>` | Search a movie in a category tree |
| `W <uid> <category> <mid> <score>` | User watches and rates a movie (insert into the leaf-oriented history tree, update the movie's rating totals) |
| `F <uid> <score>` | Collect all movies with average rating ≥ `score` into an array and heapsort them |
| `Q <uid>` | User statistics: average score over the user's history, walking the history leaves in order with an O(h) `FindNextLeaf()` |
| `M` / `P` | Print category trees / print the user hash table |

## Project structure

```
Project_1/
  main_phase01/          # main.c (event parser), streaming_service.c/.h
  testfiles-phase01/     # input files from the course (test_U5M10 ... test_U50M100)
Project_2/
  main-phase02/          # main.c (event parser), Movie.c/.h, Makefile
  testfiles-phase02/     # input files from the course
```

## Build and run

Needs `gcc` and `make` (Linux, macOS or WSL).

**Phase 1**

```sh
cd Project_1/main_phase01
gcc -g -fcommon main.c streaming_service.c -o cs240StreamingService
./cs240StreamingService ../testfiles-phase01/testfiles/test_U5M10
```

`-fcommon` is needed with GCC 10 or newer, because the header defines global variables (see the open issues).

**Phase 2**

```sh
cd Project_2/main-phase02
make
./cs240StreamingServicePhaseb ../testfiles-phase02/u5_a10_R_A_I.txt
```

Phase 2 prints extra debug lines to stderr. Add `2>/dev/null` to see only the event output.

Example (Phase 1, first lines of `test_U5M10`):

```
R 4
  Users= 1,4
DONE
A 0 5 2013
  New movies=0 5 2013,1 1 2016,4 2 1984,
DONE
```

## Testing

Both phases were built and run on all the course input files with GCC 13.

- **Phase 2** runs all 13 input files without crashes. AddressSanitizer reports only memory leaks.
- **Phase 1** runs all 5 input files to the end, but AddressSanitizer finds a use-after-free in unregister, and some edge cases crash.

Known problems are tracked in the [issues](https://github.com/DennisSab/Data-Structures/issues).

## Author

**Ntenis Sampani** ([@DennisSab](https://github.com/DennisSab))
