[2016](https://github.com/mstksg/advent-of-code/wiki/Reflections-2016) / 2017 / [2018](https://github.com/mstksg/advent-of-code/wiki/Reflections-2018) / [2019](https://github.com/mstksg/advent-of-code/wiki/Reflections-2019) / [2020](https://github.com/mstksg/advent-of-code/wiki/Reflections-2020) / [2021](https://github.com/mstksg/advent-of-code/wiki/Reflections-2021) / [2022](https://github.com/mstksg/advent-of-code/wiki/Reflections-2022) / [2023](https://github.com/mstksg/advent-of-code/wiki/Reflections-2023) / [2024](https://github.com/mstksg/advent-of-code/wiki/Reflections-2024) / [2025](https://github.com/mstksg/advent-of-code/wiki/Reflections-2025) / [2026](https://github.com/mstksg/advent-of-code/wiki/Reflections-2026)

Table of Contents
-----------------

* [Day 1](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-1)
* [Day 2](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-2)
* [Day 3](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-3)
* [Day 4](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-4)
* [Day 5](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-5)
* [Day 6](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-6)
* [Day 7](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-7)
* [Day 8](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-8)
* [Day 9](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-9)
* [Day 10](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-10)
* [Day 11](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-11)
* [Day 12](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-12)
* [Day 13](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-13)
* [Day 14](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-14)
* [Day 15](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-15)
* [Day 16](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-16)
* [Day 17](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-17)
* [Day 18](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-18) (benchmark only)
* [Day 19](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-19)
* [Day 20](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-20)
* [Day 21](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-21) (benchmark only)
* [Day 22](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-22) (benchmark only)
* [Day 23](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-23) (benchmark only)
* [Day 24](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-24) (benchmark only)
* [Day 25](https://github.com/mstksg/advent-of-code/wiki/Reflections-2017#day-25) (benchmark only)


Day 1
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day01.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d01p]* / *[Code][d01g]* / *[Standalone][d01s]*

[d01p]: https://adventofcode.com/2017/day/1
[d01g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day01.hs
[d01s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day01.md

We can generate a list of consecutive items (while looping around) very crudely
using:

```haskell
conseqs :: [a] -> [(a,a)]
conseqs (x:xs) = zip (x:xs) (xs ++ [x])
```

For part 2, we can generate a list of "opposite" items by zipping a bisected
list:

```haskell
bisect :: [a] -> ([a], [a])
bisect xs = splitAt (length xs `div` 2) xs

uncurry zip . bisect :: [a] -> [(a,a)]
```

From either of these, we can select the ones that are "matching" by filtering
for equal tuples:

```haskell
matchings :: Eq a => [(a,a)] -> [a]
matchings = map fst . filter (\(x,y) -> x == y)
```

The result is the sum of all of the "matched" numbers, so in the end, we have:

```haskell
day01a :: [Int] -> Int
day01a =        sum . matchings . (      conseqs       )

day01b :: [Int] -> Int
day01b = (*2) . sum . matchings . (uncurry zip . bisect)
```

Note that we do need to "double count" for Part 2.

We could parse the actual strings into `[Int]` by just using
`map digitToInt :: String -> [Int]`


### Day 1 Benchmarks

```
>> Day 01a
benchmarking...
time                 16.55 μs   (16.38 μs .. 16.76 μs)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 16.56 μs   (16.43 μs .. 16.87 μs)
std dev              630.8 ns   (350.0 ns .. 1.022 μs)
variance introduced by outliers: 45% (moderately inflated)

* parsing and formatting times excluded

>> Day 01b
benchmarking...
time                 22.08 μs   (21.97 μs .. 22.17 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 22.08 μs   (22.02 μs .. 22.15 μs)
std dev              206.1 ns   (151.8 ns .. 253.8 ns)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 2
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day02.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d02p]* / *[Code][d02g]* / *[Standalone][d02s]*

[d02p]: https://adventofcode.com/2017/day/2
[d02g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day02.hs
[d02s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day02.md

Good stream processing demonstration.  Both problems just boil down to summing
a function on all lines:

```haskell
day02a :: [[Int]] -> Int
day02a = sum . map checkA

day02b :: [[Int]] -> Int
day02b = sum . map checkB
```

`checkA` is just the maximum minus the minimum:

```haskell
checkA :: [Int] -> Int
checkA xs = maximum xs - minimum xs
```

`checkB` requires you to "find" an item subject to several constraints, and
this can be done using the list monad instance (to pretend to be writing
Prolog) or simply a list comprehension.

```haskell
checkB :: [Int] -> Int
checkB xs = head $ do
    y:ys   <- tails (sort xs)
    (d, 0) <- (`divMod` y) <$> ys
    return d
```

First we list all of our "possibilities" that we want to search -- we consider
all `y : ys`, where `y` is some element in our list, and `ys` is all of items
greater than or equal to `y` in the list.

Then we consider the `divMod` of any number in `ys` by `y`, but only the ones
that give a `mod` of 0 (the *perfect divisor* of `y` in `ys`).

Our result is `d`, the result of the perfect division.

Parsing is pretty straightforward again; we can use `map (map read . words) .
lines :: String -> [[Int]]` to split by lines, then by words, and `read` every
word.


### Day 2 Benchmarks

```
>> Day 02a
benchmarking...
time                 760.3 ns   (757.2 ns .. 765.3 ns)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 758.9 ns   (757.8 ns .. 760.7 ns)
std dev              4.877 ns   (3.637 ns .. 7.204 ns)

* parsing and formatting times excluded

>> Day 02b
benchmarking...
time                 19.68 μs   (19.62 μs .. 19.74 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 19.69 μs   (19.65 μs .. 19.73 μs)
std dev              159.4 ns   (125.9 ns .. 209.0 ns)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 3
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day03.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d03p]* / *[Code][d03g]* / *[Standalone][d03s]*

[d03p]: https://adventofcode.com/2017/day/3
[d03g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day03.hs
[d03s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day03.md

My Day 3 solution revolves around the `Trail` monoid:

```haskell
newtype Trail a = Trail { runTrail :: a -> ([a], a) }
instance Semigroup (Trail a) where
    f <> g = Trail $ \x -> let (xs, y) = runTrail f x
                               (ys, z) = runTrail g y
                           in  (xs ++ ys, z)
instance Monoid (Trail a) where
    mempty  = Trail ([],)
    mappend = (<>)
```

Which describes a function that "leaves a trail" as it is being run.  The
`mappend`/`<>` action composes two functions together (one after the other),
and also combines the "trails" that they leave behind.

In an unrelated monoid usage, we have

```haskell
type Pos = (Sum Int, Sum Int)
```

So `p1 <> p2` will be the component-wise addition of two points.

To start off, we build `ulam :: [Pos]`, an *infinite list* of positions, starting
from the middle of the spiral and moving outwards.  `ulam !! 0` would be the
very center (the 1st position), `ulam !! 10` would be the 11th position, etc.

We build this spiral using `move`, our most basic `Trail`:

```haskell
move :: Pos -> Trail Pos
move p = Trail $ \p0 -> ([p0 <> p], p0 <> p)
```

`move (1,0)` would give a `Trail` that *moves* one tile to the right, and
leaves the new position in its trail.

We can then build the entire spiral by `<>`ing (using `foldMap`) `Trail`s
forever:

```haskell
spiral :: Trail Pos
spiral = move (0,0)
      <> foldMap loop [1..]
  where
    loop :: Int -> Trail Pos
    loop n = stimes (2*n-1) (move ( 1, 0))
          <> stimes (2*n-1) (move ( 0, 1))
          <> stimes (2*n  ) (move (-1, 0))
          <> stimes (2*n  ) (move ( 0,-1))
```

And for `ulam`, we run the `Trail` from `(0,0)`, and get the trail list (`fst`).

```haskell
ulam :: [Pos]
ulam = fst $ runTrail spiral (0,0)
```

### Part 1

Part 1 is then just getting the `nth` item in `ulam`, and calculating its
distance from the center:

```haskell
day03a :: Int -> Int
day03a i = norm $ ulam !! (i - 1)
  where
    norm (Sum x, Sum y) = abs x + abs y
```

### Part 2

For Part 2, we keep the state of the filled out cells as a `Map Pos Int`, which
stores the number at each position.  If the position has not been "reached"
yet, it will not be in the `Map`.

We can use `State` to compose these functions easily.  Here we write a function
that takes a position and fills in that position's value in the `Map`
appropriately, and returns the new value at that position:

```haskell
updateMap :: Pos -> State (M.Map Pos Int) Int
updateMap p = state $ \m0 ->
    let newPos = sum . mapMaybe (`M.lookup` m0) $
          [ p <> (Sum x, Sum y) | x <- [-1 .. 1]
                                , y <- [-1 .. 1]
                                , x /= 0 || y /= 0
                                ]
    in  (newPos, M.insertWith (const id) p newPos m0)
```

We use `M.insertWith (const id)` instead of `M.insert` because we don't want to
overwrite any previous entries.

Since we wrote `updateMap` using `State`, we can just `traverse` over `ulam` --
if `updateMap p` updates the map at point `p` and returns the new value at that
position, then `traverse updateMap ulam` updates updates the map at every
position in `ulam`, one-by-one, and returns the new values at each position.

```haskell
cellNums :: [Int]
cellNums = flip evalState (M.singleton (0, 0) 1) $
    traverse updateMap ulam
```

And so part 2 is just finding the first item matching some predicate, which is
just `find` from *base*:

```haskell
day03b :: Int -> Int
day03b i = fromJust $ find (> i) cellNums
```


### Day 3 Benchmarks

```
>> Day 03a
benchmarking...
time                 2.612 ms   (2.504 ms .. 2.777 ms)
                     0.988 R²   (0.976 R² .. 0.998 R²)
mean                 2.607 ms   (2.577 ms .. 2.658 ms)
std dev              142.7 μs   (102.1 μs .. 197.2 μs)
variance introduced by outliers: 37% (moderately inflated)

* parsing and formatting times excluded

>> Day 03b
benchmarking...
time                 146.7 ns   (146.5 ns .. 147.0 ns)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 146.4 ns   (146.2 ns .. 146.6 ns)
std dev              647.0 ps   (438.4 ps .. 949.6 ps)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 4
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day04.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d04p]* / *[Code][d04g]* / *[Standalone][d04s]*

[d04p]: https://adventofcode.com/2017/day/4
[d04g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day04.hs
[d04s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day04.md

Day 4 is very basic stream processing.  Just filter for lines that have "all
unique" items, and count how many lines are remaining.

Part 1 and Part 2 are basically the same, except Part 2 checks for uniqueness
up to ordering of letters.  If we sort the letters in each word first, this
normalizes all of the words so we can just use `==`.

```haskell
day04a :: [[String]] -> Int
day04a = length . filter uniq

day04b :: [[String]] -> Int
day04b = length . filter uniq . (map . map) sort
```

All that's left is finding a function to tell us if all of the items in a list
are unique.

```haskell
uniq :: Eq a => [a] -> Bool
uniq xs = length xs == length (nub xs)
```

There are definitely ways of doing this that scale better, but given that all
of the lines in my puzzle input are less than a dozen words long, it's really
not worth it to optimize!

(We can parse the input into a list of list of strings using
`map words . lines :: String -> [[String]]`)


### Day 4 Benchmarks

```
>> Day 04a
benchmarking...
time                 135.9 μs   (134.9 μs .. 137.1 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 136.1 μs   (135.7 μs .. 136.8 μs)
std dev              1.910 μs   (1.596 μs .. 2.574 μs)

* parsing and formatting times excluded

>> Day 04b
benchmarking...
time                 699.4 μs   (697.2 μs .. 702.4 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 699.2 μs   (698.1 μs .. 701.1 μs)
std dev              4.911 μs   (3.973 μs .. 6.061 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 5
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day05.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d05p]* / *[Code][d05g]* / *[Standalone][d05s]*

[d05p]: https://adventofcode.com/2017/day/5
[d05g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day05.hs
[d05s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day05.md

Day 5 centers around the `Tape` zipper:

```haskell
data Tape a = Tape { _tLefts  :: [a]
                   , _tFocus  :: a
                   , _tRights :: [a]
                   }
  deriving Show
```

We have the "focus" (the current pointer position), the items to the left of
the focus (in reverse order, starting from the item closest to the focus), and
the items to the right of the focus.

Tape is neat because moving one step to the left or right is O(1).  It's also
"type-safe" in our situation, unlike an `IntMap`, because it enforces a solid
unbroken tape space.

One fundamental operation on a tape is `move`, which moves the focus on a tape
to the left or right by an `Int` offset.  If we ever reach the end of the list,
it's `Nothing`.

```haskell
-- | `move n` is O(n)
move :: Int -> Tape Int -> Maybe (Tape Int)
move n (Tape ls x rs) = case compare n 0 of
    LT -> case ls of
      []    -> Nothing
      l:ls' -> move (n + 1) (Tape ls' l (x:rs))
    EQ -> Just (Tape ls x rs)
    GT -> case rs of
      []    -> Nothing
      r:rs' -> move (n - 1) (Tape (x:ls) r rs')
```

Now we just need to simulate the machine in the puzzle:

```haskell
step
    :: (Int -> Int)         -- ^ cell update function
    -> Tape Int
    -> Maybe (Tape Int)
step f (Tape ls x rs) = move x (Tape ls (f x) rs)
```

At every step, move based on the item at the list focus, and update that item
accordingly.

We can write a quick utility function to continually apply a `a -> Maybe a`
until we hit a `Nothing`:

```haskell
iterateMaybe :: (a -> Maybe a) -> a -> [a]
iterateMaybe f x0 = x0 : unfoldr (fmap dup . f) x0
  where
    dup x = (x,x)
```

And now we have our solutions.  Part 1 and Part 2 are pretty much the same,
except for different updating functions.

```haskell
day05a :: Tape Int -> Int
day05a = length . iterateMaybe (step update)
  where
    update x = x + 1

day05b :: Tape Int -> Int
day05b = length . iterateMaybe (step update)
  where
    update x
      | x >= 3    = x - 1
      | otherwise = x + 1
```

Note that we do have to parse our `Tape` from an input string.  We can do this
using something like:

```haskell
parse :: String -> Tape Int
parse (map read.lines->x:xs) = Tape [] x xs
parse _                      = error "Expected at least one line"
```

Parsing the words in the line, and setting up a `Tape` focused on the far left
item.


### Day 5 Benchmarks

```
>> Day 05a
benchmarking...
time                 1.148 s    (1.128 s .. 1.165 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 1.141 s    (1.135 s .. 1.145 s)
std dev              5.736 ms   (473.6 μs .. 7.125 ms)
variance introduced by outliers: 19% (moderately inflated)

>> Day 05b
benchmarking...
time                 2.783 s    (2.694 s .. 2.855 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 2.775 s    (2.760 s .. 2.793 s)
std dev              17.54 ms   (12.53 ms .. 20.50 ms)
variance introduced by outliers: 19% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 6
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day06.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d06p]* / *[Code][d06g]* / *[Standalone][d06s]*

[d06p]: https://adventofcode.com/2017/day/6
[d06g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day06.hs
[d06s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day06.md

Day 6 is yet another simulation of a virtual machine.  There might be an
analytic way to do things, but input size is small enough that you can just
directly simulate the machine in a reasonable time.

### Step

At the most basic level, we need to write a function to advance the simulation
one step in time:

```haskell
step :: V.Vector Int -> V.Vector Int
step v = V.accum (+) v' ((,1) <$> indices)
  where
    maxIx     = V.maxIndex v
    numBlocks = v V.! maxIx
    v'        = v V.// [(maxIx, 0)]
    indices   = (`mod` V.length v) <$> [maxIx + 1 .. maxIx + numBlocks]
```

`V.accum (+) v' ((,1) <$> indices)` will increment all indices in `indices` in
the vector by 1 -- potentially more than once times if it shows up in `indices`
multiple times.  For example, if `indices` is `[4,7,1,2,4]` will increment the
numbers at indices 4, 7, 1, 2, and 4 again (so the number at position 4 will be
incremented twice).

All that's left is generating `indices`.  We know we need an entry for every
place we want to "drop a block".  We get the starting index using `V.maxIndex`,
and so get the number of blocks to drop using `v V.! maxIx`.  Our list of
indices is just `[maxIx + 1 .. maxIx + numBlocks]`, but all `mod`'d by by the
size of `v` so we cycle through the indices.

We must remember to re-set the starting position's value to `0` before we
start.

Thanks to [glguy][] for the idea to use `accum`!

[glguy]: https://twitter.com/glguy

### Loop

We can now just `iterate step :: [V.Vector Int]`, which just contains an
infinite list of steps.  We want to now find the loops.

To do this, we can scan across `iterate step`.  We keep track of a `m :: Map a
Int`, which stores all of the previously seen states (as keys), along with *how
long ago* they were seen. We also keep track of the number of steps we have
taken so far (`n`)

```haskell
findLoop :: Ord a => [a] -> (Int, Int)
findLoop = go 0 M.empty
  where
    go _ _ []     = error "We expect an infinite list"
    go n m (x:xs) = case M.lookup x m of
        Just l  -> (n, l)
        Nothing -> go (n + 1) (M.insert x 1 m') xs
      where
        m' = succ <$> m
```

At every step, if the `Map` *does* include the previously seen state as a key,
then we're done.  We return the associated value (how long ago it was seen) and
the number of steps we have taken so far.

Otherwise, insert the new state into the `Map`, update all of the old
"last-time-seen" values (by fmapping `succ`), and move on.

### All Together

We have our whole challenge:

```haskell
day06 :: V.Vector Int -> (Int, Int)
day06 = findLoop . iterate step
```

Part 1 is the `fst` of that, and Part 2 is the `snd` of that.

We can parse the input using `V.fromList . map read . words :: String ->
V.Vector Int`.


### Day 6 Benchmarks

```
>> Day 06a
benchmarking...
time                 414.1 ms   (406.8 ms .. 423.3 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 412.6 ms   (409.0 ms .. 414.6 ms)
std dev              3.431 ms   (962.7 μs .. 4.461 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded

>> Day 06b
benchmarking...
time                 407.4 ms   (370.6 ms .. 457.1 ms)
                     0.998 R²   (0.995 R² .. 1.000 R²)
mean                 409.2 ms   (398.5 ms .. 421.6 ms)
std dev              12.73 ms   (6.033 ms .. 17.81 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 7
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day07.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d07p]* / *[Code][d07g]* / *[Standalone][d07s]*

[d07p]: https://adventofcode.com/2017/day/7
[d07g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day07.hs
[d07s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day07.md

We can just build the tree in Haskell.  We have basically a simple rose tree of
`Int`s, so we can use `Tree Int` from `Data.Tree` (from the *containers*
package).

### Part 1

Our input is essentially `M.Map String (Int, S.Set String)`, a map of string
labels to their weights and the labels of their leaves.

```haskell
-- | Returns the root label and the tree
buildTree
    :: M.Map String (Int, S.Set String)
    -> (String, Tree Int)
buildTree m = (root, result)
  where
    allChildren :: S.Set String
    allChildren = S.unions (snd <$> toList m)
    root :: String
    root = S.findMax $ M.keysSet m `S.difference` allChildren

    result :: Tree Int
    result = flip unfoldTree root $ \p ->
      let (w, cs) = m M.! p
      in  (w, toList cs)

```

Building a tree is pretty simple with `unfoldTree :: (a -> [b] -> (a,[b])) -> b
-> Tree a`.  Given an initial seed value, and a way to give a "result" (node
content) and all new seeds, it can unfold out a tree for us.  The initial seed
is the root node, and the unfolding process looks up the weights and all of the
children of the given label.

The only complication now is finding the "root" of the entire tree.  This is
simply the only symbol that is not in the union of all children sets.

We technically don't need the strings in the tree, but we do need it for Part
1, so we can return it as a second input using a tuple.

```haskell
day07a :: M.Map String (Int, S.Set String) -> String
day07a = fst . buildTree
```

One nice thing about using a tree is that we can actually visualize it using
`drawTree :: Tree String -> String` from *containers*!  It's kind of big though
so it's difficult to inspect for our actual input, but it's nice for being able
to check the sample input.

### Part 2

Time to find the bad node.

```haskell
findBad :: Tree Int -> Maybe Int
findBad t0 = listToMaybe badChildren <|> anomaly
  where
    badChildren :: [Int]
    badChildren = mapMaybe findBad $ subForest t0
    weightMap :: M.Map Int [Int]
    weightMap = M.fromListWith (++)
              . map (\t -> (sum t, [rootLabel t]))
              $ subForest t0
    anomaly :: Maybe Int
    anomaly = case sortOn (length . snd) (M.toList weightMap) of
      -- end of the line
      []                       -> Nothing
      -- all weights match
      [_]                      -> Nothing
      -- exactly one anomaly
      [(wTot1, [w]),(wTot2,_)] -> Just (w + (wTot2 - wTot1))
      -- should not happen
      _                        -> error "More than one anomaly for node"
```

At the heart of it all, we check if *any of the children* are bad, before
checking if the current node itself is bad.  This is because any anomaly on the
level of our current node is not fixable if there are any errors in children
nodes.

To isolate bad nodes, I built a `Map Int [Int]`, which is a map of unique
"total weight" to a list of all of the immediate child weights that have that
total weight.  We can build a total weight by just using `sum :: Tree Int ->
Int`, which adds up all of the weights of all of the child nodes.

If this map is empty, it means that there are no children.  `Nothing`, no
anomaly.

If this map has one item, it means that there is only one unique total weight
amongst all of the child nodes.  `Nothing`, no anomaly.

If the map has two items, it means that there are two distinct total weights,
and one of those should have exactly *one* corresponding child node.  (We can
sort the list to ensure that that anomaly node is the first one in the list)

From here we can compute what that anomaly node's weight (`w1`) should *really*
be, and return `Just` that.

Any other cases don't make sense (more than two distinct total weights, or a
situation where there isn't exactly one odd node)

```haskell
day07b :: M.Map String (Int, S.Set String) -> Int
day07b = fromJust . findBad . snd . buildTree
```

### Parsing

Parsing is straightforward but not trivial.

```haskell
parseLine :: String -> (String, (Int, S.Set String))
parseLine (words->p:w:ws) =
    (p, (read w, S.fromList (filter isAlpha <$> drop 1 ws)))
parseLine _ = error "No parse"

parse :: String -> M.Map String (Int, S.Set String)
parse = M.fromList . map parseLine . lines
```


### Day 7 Benchmarks

```
>> Day 07a
benchmarking...
time                 21.97 ns   (21.77 ns .. 22.40 ns)
                     0.998 R²   (0.994 R² .. 1.000 R²)
mean                 22.12 ns   (21.91 ns .. 22.92 ns)
std dev              1.080 ns   (456.1 ps .. 2.027 ns)
variance introduced by outliers: 72% (severely inflated)

* parsing and formatting times excluded

>> Day 07b
benchmarking...
time                 40.54 μs   (40.41 μs .. 40.69 μs)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 40.90 μs   (40.62 μs .. 41.81 μs)
std dev              1.563 μs   (435.4 ns .. 3.212 μs)
variance introduced by outliers: 42% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 8
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day08.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d08p]* / *[Code][d08g]* / *[Standalone][d08s]*

[d08p]: https://adventofcode.com/2017/day/8
[d08g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day08.hs
[d08s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day08.md

Happy to see that Day 8, like day 7, is another problem that is very suitable
for Haskell! :)

I decided to make an ADT to encode each instruction

```haskell
data Instr = Instr { _iRegister  :: String
                   , _iUpdate    :: Int
                   , _iCondReg   :: String
                   , _iPredicate :: Int -> Bool
                   }
```

It includes a register to update, an update amount, a register to check for a
condition, and a predicate to apply to see whether or not to apply an update.

So something like

```
b inc 5 if a > 1
```

would be parsed as

```haskell
Instr { _iRegister  = "b"
      , _iUpdate    = 5
      , _iCondReg   = "a"
      , _iPredicate = (> 1)
      }
```

From this, our updating function `step` is basically following the logic of the
puzzle's update process:

```haskell
step :: M.Map String Int -> Instr -> M.Map String Int
step m (Instr r u c p)
  | p (M.findWithDefault 0 c m) = M.insertWith (+) r u m
  | otherwise                   = m
```

### Part 1

So this makes Part 1 basically a simple `foldl`, to produce the final `Map` of
all the registers.  Then we use `maximum :: Ord v => Map k v -> v` to get the
maximum register value.

```haskell
day08a :: [Instr] -> Int
day08a = maximum . foldl' step M.empty
```

Note that this might potentially give the wrong answer if all register values
in the `Map` are negative.  Then `maximum` of our `Map` would be negative, but
there are still registers that exist with `0` that aren't in our `Map`.

### Part 2

Part 2 is basically a simple `scanl`.

```haskell
day08b :: [Instr] -> Int
day08b = maximum . foldMap toList . scanl' step M.empty
```

`foldl` gave us the *final* `Map`, but `scanl` gives us *all the intermediate*
`Map`s that were formed along the way.

We want the maximum value that was ever seen, so we use `foldMap toList :: [Map
k v] -> [v]` to get a list of all values ever seen, and `maximum` that list.
There are definitely more efficient ways to do this!  The same caveat
(situation where all registers are always negative) applies here.

By the way, isn't it neat that switching between Part 1 and Part 2 is just
switching between `foldl` and `scanl`?  (Observation thanks to [cocreature][])
Higher order functions and purity are the best!

[cocreature]: https://twitter.com/cocreature

### Parsing

Again, parsing an `Instr` is straightforward but non-trivial.

```haskell
parseLine :: String -> Instr
parseLine (words->r:f:u:_:c:o:x:_) =
    Instr { _iRegister  = r
          , _iUpdate    = f' (read u)
          , _iCondReg   = c
          , _iPredicate = (`op` read x)
          }
  where
    f' = case f of
      "dec" -> negate
      _     -> id
    op = case o of
      ">"  -> (>)
      ">=" -> (>=)
      "<"  -> (<)
      "<=" -> (<=)
      "==" -> (==)
      "!=" -> (/=)
      _    -> error "Invalid op"
parseLine _ = error "No parse"
```

Care has to be taken to ensure that `dec 5`, for instance, is parsed as an
update of `-5`.

It is interesting to note that -- as a consequence of laziness -- `read u` and
`f'` might never be evaluated, and `u` and `f` might never be parsed.  This is
because if the condition is found to be negative for a line, the `_iUpdate`
field is never used, so we can throw away `u` and `f` without ever evaluating
them!


### Day 8 Benchmarks

```
>> Day 08a
benchmarking...
time                 4.426 ms   (4.302 ms .. 4.526 ms)
                     0.997 R²   (0.995 R² .. 0.999 R²)
mean                 4.528 ms   (4.470 ms .. 4.632 ms)
std dev              269.0 μs   (183.3 μs .. 384.6 μs)
variance introduced by outliers: 36% (moderately inflated)

>> Day 08b
benchmarking...
time                 4.202 ms   (4.162 ms .. 4.279 ms)
                     0.997 R²   (0.993 R² .. 0.999 R²)
mean                 4.271 ms   (4.237 ms .. 4.335 ms)
std dev              152.8 μs   (93.66 μs .. 269.5 μs)
variance introduced by outliers: 17% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 9
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day09.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d09p]* / *[Code][d09g]* / *[Standalone][d09s]*

[d09p]: https://adventofcode.com/2017/day/9
[d09g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day09.hs
[d09s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day09.md

Today I actually decided to [live stream][d9s] my leader board attempt!
Admittedly I was in a new and noisy environment, so adding live streaming to
that only made my attempt a bit more complicated :)

[d9s]: https://www.twitch.tv/videos/207969022

Anyway, our solution today involves the AST `Tree`:

```haskell
data Tree = Garbage String
          | Group [Tree]
```

Getting the score is a simple recursive traversal:

```haskell
treeScore :: Tree -> Int
treeScore = go 1
  where
    go _ (Garbage _ ) = 0
    go n (Group   ts) = n + sum (go (n + 1) <$> ts)

```

Getting the total amount of garbage is, as well:

```haskell
treeGarbage :: Tree -> Int
treeGarbage (Garbage n ) = length n
treeGarbage (Group   ts) = sum (treeGarbage <$> ts)
```

And so that's essentially our entire solution:

```haskell
day09a :: Tree -> Int
day09a = treeScore

day09b :: Tree -> Int
day09b = treeGarbage
```

### Parsing

Parsing was simpler than I originally thought it would be.  We can use the
*megaparsec* library's parser combinators:

```haskell
parseTree :: Parser Tree
parseTree = P.choice [ Group   <$> parseGroup
                     , Garbage <$> parseGarbage
                     ]
  where
    parseGroup :: Parser [Tree]
    parseGroup = P.between (P.char '{') (P.char '}') $
        parseTree `P.sepBy` P.char ','
    parseGarbage :: Parser String
    parseGarbage = P.between (P.char '<') (P.char '>') $
        catMaybes <$> many garbageChar
      where
        garbageChar :: Parser (Maybe Char)
        garbageChar = P.choice
          [ Nothing <$ (P.char '!' *> P.anyChar)
          , Just    <$> P.noneOf ">"
          ]
```

Our final `Tree` is either a `Group` (parsed with `parseGroup`) or `Garbage`
(parsed with `parseGarbage`).

*   `parseGroup` parses `Tree`s separated by `,`, between curly brackets.
*   `parseGarbage`  parses many consecutive valid garbage tokens (Which may or
    may not contain a valid garbage character, `Maybe Char`), between angled
    brackets.  It `catMaybe`s the contents of all of the tokens to get all
    actual garbage characters.

    Thanks to [rafl][] for the idea of using `many` and `between` for
    `parseGarbage` instead of my original explicitly recursive solution!

[rafl]: https://github.com/rafl

And so we have:

```haskell
parse :: String -> Tree
parse = either (error . show) id . P.runParser parseTree ""
```

We do need to handle the case where the parser doesn't succeed, since
`runParser` returns an `Either`.


### Day 9 Benchmarks

```
>> Day 09a
benchmarking...
time                 1.908 ms   (1.886 ms .. 1.940 ms)
                     0.996 R²   (0.992 R² .. 0.999 R²)
mean                 1.911 ms   (1.885 ms .. 1.957 ms)
std dev              112.4 μs   (66.47 μs .. 163.9 μs)
variance introduced by outliers: 43% (moderately inflated)

>> Day 09b
benchmarking...
time                 1.304 ms   (1.282 ms .. 1.339 ms)
                     0.994 R²   (0.987 R² .. 0.998 R²)
mean                 1.304 ms   (1.293 ms .. 1.324 ms)
std dev              61.15 μs   (37.03 μs .. 87.91 μs)
variance introduced by outliers: 35% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 10
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day10.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d10p]* / *[Code][d10g]* / *[Standalone][d10s]*

[d10p]: https://adventofcode.com/2017/day/10
[d10g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day10.hs
[d10s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day10.md

*([stream][d10s])*

[d10s]: https://www.twitch.tv/videos/208287550

I feel like I actually had a shot today, if it weren't for a couple of silly
mistakes! :(  First I forgot to add a number, then I had a stray newline in my
input for some reason.  For Day 9, I struggled to get an idea of what's going
on, but once I had a clear plan, the rest was easy.  For Day 10, the clear idea
was fast, but the many minor lapses along the way were what probably delayed me
the most :)

Our solution today revolves around this state type:

```haskell
data HashState = HS { _hsVec  :: V.Vector Int
                    , _hsPos  :: Word8
                    , _hsSkip :: Word8
                    }
```

Interesting note -- this `Vector, Int` pairing is actually something that has
come up *a lot* over the previous Advent of Code puzzles.  It's basically a
vector attached with some "index" (or "focus").  It's actually a manifestation
of the [*Store* Comonad][store].  Something like this really would have made a
lot of the previous puzzles really simple, or at least would have been very
suitable for their implementations.

[store]: http://hackage.haskell.org/package/comonad-5.0.2/docs/Control-Comonad-Store.html

### Part 1

Anyway, most of the algorithm boils down to a `foldl` with this state on some
list of inputs:

```haskell
step :: HashState -> Word8 -> HashState
step (HS v0 p0 s0) n = HS v1 p1 s1
  where
    ixes = fromIntegral . (+ p0) <$> init [0 .. n]
    vals = (v0 V.!) <$> ixes
    v1   = v0 V.// zip ixes (reverse vals)
    p1   = p0 + n + s0
    s1   = s0 + 1
```

Our updating function is somewhat of a direct translation of the requirements.
All of the indices to update are enumerated using `[0 .. n]`.  But, we only
want the first `n` items (we don't want to actually include `n`, just `n - 1`),
so we can take the `init` of it.  We shift their positions by `+ p0`.

The "trick" to the cyclic vector is that `Word8` addition is modular
arithmetic, so this will actually cause overflows to wrap around like we
require.  For example, `(+ 253) <$> [0..5]` is `[253,254,255,0,1,2]`

We also need the *values* at each of the indices, so we map `(v0 V.!)` over our
list of indices.

Finally, we use `(//) :: Vector a -> [(Int, a)] -> Vector a` to
update all of the items necessary.  `//` replaces all of the indices in the
list with the values they are paired up with.  For us, we want to put the items
back in the list in reverse order, so we zip `ixes` and `reverse vals`, so that
the indices at `ixes` are set to be the values `reverse vals`.

Our new position is `p0 + n + s0` -- the current position plus the length plus
the skip count.  Again, because of `Word8` arithmetic, this wraps around at
`255`, so it has the behavior we want.

Now we can iterate this using `foldl'`

```haskell
process :: [Word8] -> V.Vector Int
process = _hsVec . foldl' step hs0
  where
    hs0 = HS (V.generate 256 id) 0 0
```

From here, we can write our Part 1:

```haskell
day10a :: [Int] -> Int
day10a = product . V.take 2 . process
```

We can parse our input using `map read . splitOn "," :: String -> [Int]`,
`splitOn` from the *[split][]* library.

[split]: http://hackage.haskell.org/package/split

### Part 2

Part 2 is pretty straightforward in that the *logic* is extremely simple, just
do a series of transformations.

First we can make the "knot hash" itself:

```haskell
knothash :: String -> [Word8]
knothash = map (foldr xor 0) . chunksOf 16 . V.toList . process
         . concat . replicate 64 . (++ salt)
         . map (fromIntegral . ord)
  where
    salt  = [17, 31, 73, 47, 23]
```

We:

1.  Append the salt bytes at the end
2.  `concat . replicate 64 :: [a] -> [a]`, replicate the list of inputs 64 times
3.  `process` things like how we did in Part 1
4.  Break into chunks of 16 (using `chunksOf` from the *[split][]* library)
5.  `foldr` each chunk of 16 using `xor`

And our actual `day10b` is then just applying this and printing this as hex:

```haskell
day10b :: [Word8] -> String
day10b = concatMap (printf "%02x") . knothash
```

We leverage the `printf` formatter from `Text.Printf` to generate the hex,
being careful to ensure we pad the result.

Not super complicated, it's just that there are so many steps
described in the puzzle!


### Day 10 Benchmarks

```
>> Day 10a
benchmarking...
time                 101.4 μs   (98.25 μs .. 105.5 μs)
                     0.992 R²   (0.989 R² .. 0.998 R²)
mean                 98.70 μs   (96.77 μs .. 100.9 μs)
std dev              6.345 μs   (3.817 μs .. 8.713 μs)
variance introduced by outliers: 64% (severely inflated)

* parsing and formatting times excluded

>> Day 10b
benchmarking...
time                 10.11 ms   (9.838 ms .. 10.41 ms)
                     0.994 R²   (0.984 R² .. 1.000 R²)
mean                 10.06 ms   (9.917 ms .. 10.37 ms)
std dev              573.4 μs   (142.5 μs .. 1.095 ms)
variance introduced by outliers: 29% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 11
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day11.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d11p]* / *[Code][d11g]* / *[Standalone][d11s]*

[d11p]: https://adventofcode.com/2017/day/11
[d11g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day11.hs
[d11s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day11.md

Nothing too interesting here!  Just a straightforward application of the great
*[grid][]* library.

[grid]: https://hackage.haskell.org/package/grid

We barely need to wrap its `neighbor` function (which lets us move in a given
direction) for our usage:

```haskell
step :: (Int, Int) -> HexDirection -> (Int, Int)
step p = fromJust . neighbour UnboundedHexGrid p

day11a :: [HexDireciton] -> Int
day11a = distance UnboundedHexGrid (0,0) . foldl' step (0,0)
```

It's just a `foldl` of `neighbor`, and then finding the distance at the final
point.

And, like day 8's solution, all we need for Part 2 is to switch `foldl'` to
`scanl`:

```haskell
day11a :: [HexDireciton] -> Int
day11b = maximum . map (distance UnboundedHexGrid (0,0)) . scanl step (0,0)
```

`foldl` gives us the final position, but `scanl` gives us the intermediate
ones.  We just map our distance function onto all of the intermediate positions
to get a list of intermediate distances, and take the maximum of those.

The most time consuming part was probably writing the parsing function:

```haskell
parse :: String -> [HexDirection]
parse = map (parseDir . filter isAlpha) . splitOn ","
  where
    parseDir = \case
      "nw" -> Northwest
      "n"  -> North
      "ne" -> Northeast
      "se" -> Southeast
      "s"  -> South
      "sw" -> Southwest
      d    -> error $ "Bad direction " ++ d
```

Much thanks to [Amy de Buitléir][mhwombat] for the library, which does most of
the heavy lifting :)

[mhwombat]: https://github.com/mhwombat


### Day 11 Benchmarks

```
>> Day 11a
benchmarking...
time                 3.736 ms   (3.654 ms .. 3.841 ms)
                     0.993 R²   (0.986 R² .. 0.997 R²)
mean                 3.860 ms   (3.808 ms .. 3.957 ms)
std dev              225.3 μs   (181.8 μs .. 281.0 μs)
variance introduced by outliers: 38% (moderately inflated)

>> Day 11b
benchmarking...
time                 3.480 ms   (3.444 ms .. 3.540 ms)
                     0.997 R²   (0.992 R² .. 1.000 R²)
mean                 3.470 ms   (3.453 ms .. 3.542 ms)
std dev              94.81 μs   (34.11 μs .. 201.4 μs)
variance introduced by outliers: 12% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 12
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day12.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d12p]* / *[Code][d12g]* / *[Standalone][d12s]*

[d12p]: https://adventofcode.com/2017/day/12
[d12g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day12.hs
[d12s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day12.md

For Day 12, I made a monoid that is collection of disjoint sets, which we use
to model the set of distinct "groups" in our puzzle.  The sets represent things
that are all interconnected.

```haskell
newtype Disjoints = D { getD :: S.Set IS.IntSet }
instance Monoid Disjoints where
    mempty        = D S.empty
    mappend xs ys = foldl' go ys (getD xs)
      where
        go (D zs) z = D (newGroup `S.insert` disjoints)
          where
            overlaps  = S.filter (not . IS.null . (`IS.intersection` z)) zs
            disjoints = zs `S.difference` overlaps
            newGroup  = IS.unions $ z : S.toList overlaps
```

The mappend action is union, but preserving disjoint connection property.  If
we assume that all items in a set are connected, then the merger of two
collections of disjoint groups will be a new collection of disjoint groups,
merging together any of the original sets if it is found out that their items
have any connections.

For example, merging `DG [[3,5],[8,9],[10,11]]` with `DG [[5,6,8]]` will give
`DG [[3,5,6,8,9], [10,11]]`.

Now our entire thing is just a `foldMap`.  If we treat each of the original
lines as `IS.IntSet`, a set of connected things:

```haskell
build :: [IS.IntSet] -> Disjoints
build = foldMap (D . S.singleton)
```

where `D . S.singleton :: IS.IntSet -> Disjoints`, the "single group"
`Disjoints`.

From here, querying for the size of the group containing `0`, and the number of
groups total, is pretty simple:

```haskell
day12a :: [IS.IntSet] -> Int
day12a = IS.size . fromJust
       . find (0 `IS.member`)
       . getD . build

day12b :: [IS.IntSet] -> Int
day12b = S.size . getD . build
```

Part 2 is even simpler than Part 1!

Parsing is again straightforward:

```haskell
parseLine :: String -> IS.IntSet
parseLine (words->n:_:ns) = IS.fromList $ read n
                                        : map (read . filter isDigit) ns
parseLine _               = error "No parse"

parse :: String -> [IS.IntSet]
parse = map parseLine . lines
```


### Day 12 Benchmarks

```
>> Day 12a
benchmarking...
time                 199.4 μs   (196.7 μs .. 202.1 μs)
                     0.998 R²   (0.996 R² .. 1.000 R²)
mean                 198.6 μs   (197.5 μs .. 201.0 μs)
std dev              5.477 μs   (2.583 μs .. 9.728 μs)
variance introduced by outliers: 22% (moderately inflated)

* parsing and formatting times excluded

>> Day 12b
benchmarking...
time                 744.5 μs   (741.1 μs .. 752.6 μs)
                     0.998 R²   (0.995 R² .. 1.000 R²)
mean                 747.1 μs   (741.8 μs .. 760.7 μs)
std dev              27.26 μs   (5.917 μs .. 53.59 μs)
variance introduced by outliers: 28% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 13
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day13.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d13p]* / *[Code][d13g]* / *[Standalone][d13s]*

[d13p]: https://adventofcode.com/2017/day/13
[d13g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day13.hs
[d13s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day13.md

Day 13 is a puzzle that reveals itself nicely after putting in a moment to
think of some analytic solutions.

The motion of the scanners follows a [Triangle Wave][].  I picked up the
equation on the wikipedia page:

[Triangle Wave]: https://en.wikipedia.org/wiki/Triangle_wave

```haskell
triangle range t = abs ((t - range) `mod` (range * 2) - range)
```

This is a triangle wave starting at zero, that goes from `0` to `range`.

It's probably not the cleanest solution, but it works ok as a direct
translation!  We also don't need the `abs`, since we only care about when
`triangle range t == 0`, but it doesn't hurt to leave it there for clarity.

Now we can write a function to see if you are caught at a given depth and
range:

```
caughtAt
    :: Int          -- delay
    -> (Int, Int)   -- depth, range
    -> Bool
caughtAt delay (d, r) = triangle (r - 1) (d + delay) == 0
```

Our `range` is actually one less than `triangle`'s expected range (we travel
from `0` to `r-1`).  And, `t` is `depth + delay`.  That is, if our initial
delay is 0, then `t = depth` -- it will take us `depth` picoseconds to get to
that given depth.  In general, it will take us `depth + delay` picoseconds to
get to a given depth -- a contribution from waiting to start, and a
contribution from the time it will take to actually reach that depth once we
start.


### Day 13 Benchmarks

```
>> Day 13a
benchmarking...
time                 419.2 ns   (418.2 ns .. 420.3 ns)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 418.4 ns   (417.2 ns .. 421.8 ns)
std dev              6.495 ns   (1.742 ns .. 13.48 ns)
variance introduced by outliers: 17% (moderately inflated)

* parsing and formatting times excluded

>> Day 13b
benchmarking...
time                 96.57 ms   (95.79 ms .. 97.24 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 96.36 ms   (95.97 ms .. 96.71 ms)
std dev              587.9 μs   (433.7 μs .. 760.6 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 14
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day14.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d14p]* / *[Code][d14g]* / *[Standalone][d14s]*

[d14p]: https://adventofcode.com/2017/day/14
[d14g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day14.hs
[d14s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day14.md

Part 1 is a simple application of the "knot hash" function we wrote:
different inputs.  We can make a row of a grid by running `knothash :: String
-> [Word8]` on the seed, using `printf` to format things as a binary string,
and then using `map (== '1')` to convert our binary string into a list of
`Bool`s.  These represent a list of "on" or "off" cells.

```haskell
mkRow :: String -> Int -> [Bool]
mkRow seed n = map (== '1') . concatMap (printf "%08b") . knothash
             $ seed ++ "-" ++ show n
```

Our grid is then just running this function for every row, to get a grid of
on/off cells:

```haskell
mkGrid :: String -> [[Bool]]
mkGrid seed = map (mkRow seed) [0..127]
```

The actual challenge is then just counting all of the `True`s:

```haskell
day14a :: String -> Int
day14a = length . filter id . concat . mkGrid
```

For Part 2, we can actually re-use the same `Disjoints` monoid that we used for
Day 12.  We'll just add in sets of neighboring lit points, and count how many
disjoint sets come out at the end.

We're going to leverage `Data.Ix`, to let us enumerate over all cells in a grid
with `range :: ((Int, Int), (Int, Int)) -> [(Int, Int)]`.  `Data.Ix` also gives
us `index :: (Int, Int) -> Int`, which allows us to "encode" a coordinate as an
`Int`, so we can use it with the `IntSet` that we wrote earlier.  (You could
just as easily use a `Set (Int, Int)` instead of an `IntSet` under `index`, but
it's significantly less performant)

```haskell
litGroups :: [[Bool]] -> Disjoints
litGroups grid = foldMap go (range r)
  where
    r = ((0,0),(127,127))
    isLit (x,y) = grid !! y !! x
    go p | isLit p   = D . S.singleton . IS.fromList
                     . map (index r) . (p:) . filter isLit
                     $ neighbors p
         | otherwise = mempty

neighbors :: (Int, Int) -> [(Int, Int)]
neighbors (x,y) = [ (x+dx, y+dy) | (dx, dy) <- [(0,1),(0,-1),(1,0),(-1,0)]
                                 , inBounds (x + dx) && inBounds (y + dy)
                  ]
  where
    inBounds z = z >= 0 && z < 128
```

So part 2 is just running `litGroups` and counting the resulting number of
disjoint groups:

```haskell
day14b :: String -> Int
day14b = S.size . getD . litGroups . mkGrid
```


### Day 14 Benchmarks

```
>> Day 14a
benchmarking...
time                 85.72 μs   (85.53 μs .. 85.89 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 85.57 μs   (85.48 μs .. 85.76 μs)
std dev              494.6 ns   (390.8 ns .. 690.9 ns)

* parsing and formatting times excluded

>> Day 14b
benchmarking...
time                 14.84 ms   (14.71 ms .. 15.02 ms)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 14.87 ms   (14.81 ms .. 14.93 ms)
std dev              166.1 μs   (133.0 μs .. 211.4 μs)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 15
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day15.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d15p]* / *[Code][d15g]* / *[Standalone][d15s]*

[d15p]: https://adventofcode.com/2017/day/15
[d15g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day15.hs
[d15s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day15.md

This one is a really "easy" one from a Haskell perspective.  We can just
generate the outputs of each stream as an infinite lazily linked list, take the
number of items we need, and count the pairs that match a specific predicate.

In particular, the predicate we care about is whether or not two items have the
same final 16 bits.  This is the same as checking if two integers have value
when converted to `Word16`'s (16-bit words).

The generating function, given a "factor" and a "seed", is:

```haskell
generate :: Int -> Int -> Int
generate fac = (`mod` 2147483647) . (* fac)
```

We can then just generate them infinitely (using `iterate` and an initial
seed), zip the two streams together, take the first 40000000 items, filter for
the ones where the two items match, and count the length of the resulting list.

```haskell
match :: Int -> Int -> Bool
match = (==) @Word16 `on` fromIntegral

day15a :: Int -> Int -> Int
day15a seedA seedB = length
                   . filter (uncurry match)
                   . take 4e7
                   $ zip (iterate (generate 16807) seedA)
                         (iterate (generate 48271) seedB)
```

Part 2 is pretty much the same thing, except we filter for things that are
divisible by 4 in the first list, and things that are divisible by 8 in the
second list.  To gain the "asynchronous" behavior that the problem is asking
for, we have to do this on the lists before they are zipped.  That way, all
`zip` ever sees (and pairs) are the pre-filtered lists.

```haskell
divBy :: Int -> Int -> Bool
x `divBy` b = x `mod` b == 0

day15b :: Int -> Int -> Int
day15b seedA seedB = length
                   . filter (uncurry match)
                   . take 5e6
                   $ zip (filter (`divBy` 4) . iterate (generate 16807) $ seedA)
                         (filter (`divBy` 8) . iterate (generate 48271) $ seedB)
```

All in all a very nice "functional" problem with a functional solution :)

Parsing is basically finding the seeds as the only numeric values on each line:

```
parse :: String -> (Int, Int)
parse inp = (a, b)
  where
    a:b:_ = read . filter isDigit <$> lines inp
```


### Day 15 Benchmarks

```
>> Day 15a
benchmarking...
time                 1.079 s    (1.024 s .. 1.118 s)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 1.075 s    (1.069 s .. 1.085 s)
std dev              9.650 ms   (3.296 ms .. 13.21 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded

>> Day 15b
benchmarking...
time                 726.1 ms   (717.6 ms .. 732.9 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 724.8 ms   (723.5 ms .. 726.4 ms)
std dev              1.703 ms   (662.9 μs .. 2.336 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 16
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day16.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d16p]* / *[Code][d16g]* / *[Standalone][d16s]*

[d16p]: https://adventofcode.com/2017/day/16
[d16g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day16.hs
[d16s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day16.md

Day 16 was one of my favorites!  It was what prompted this [joyful tweet][group
theory tweet]:

> Your friends: Group theory is nice but it's it'll never be useful for
> programming.
>
> #adventofcode: "You come upon a very unusual sight; a group of programs here
> appear to be dancing..."

[group theory tweet]: https://twitter.com/mstk/status/942198298672164864

One thing you can notice is that you can basically collect all of the
swaps/permutations separately, and then all of the renaming separately, and
then apply them separately.  They really exist on different "planes", so to
speak.

That being said, we can make a data structure that represents a permutation:

```haskell
newtype Perm a = P { permMap :: M.Map a a }
    deriving Show

lookupPerm :: Ord a => Perm a -> a -> a
lookupPerm p k = M.findWithDefault k k (permMap p)
```

Where a `Map` like `M.fromList [(1,3),(3,4),(4,1)]` would turn the list
`[1,2,3,4,5]` to `[3,2,4,1,5]` ("move `3` to `1`, `4` to `3`, etc.").
"Following" a permutation is done using `lookupPerm` -- `lookupPerm` for the
example permutation with `1` would give `3`., on `5` would give `5`, etc.

`Perm` is a Monoid, where `<>` is composing/sequencing permutations, and
`mempty` is the identity permutation:

```haskell
instance Ord a => Semigroup (Perm a) where
    x <> y = P $ (lookupPerm x <$> permMap y) `M.union` permMap x
instance Ord a => Monoid (Perm a) where
    mappend = (<>)
    mempty  = P M.empty
```

A full description of a dance is then just a collection of shufflings and a
collection of renamings:

```haskell
type Dance = (Perm Int, Dual (Perm Char))
```

We use `Dual (Perm Char)` to describe the renamings because renamings compose
in the opposite direction of shuffles.  `Dual` is a newtype wrapper that gives
a new `Monoid` instance where `<>` is backwards (`mappend (Dual x) (Dual y) =
Dual (mappend y x)`)

Because of the `Monoid` instance of tuples, `Dance` is a `Monoid`, where
composing dances is composing the two permutations.

We can "apply" a Dance:

```haskell
runDance :: Dance -> String
runDance (pI, pN) = lookupPerm (getDual pN)
                  . toName
                  . lookupPerm pI
                <$> [0..15]
  where
    toName c = chr (c + ord 'a')
```

Which is, for all of the slots in our domain (`[1..15]`), we follow `pI` (the
shuffles), assign them their proper names (with `toName`), and follow `pN` (the
renamings).

From here, we can write a function to parse a single dance move:

```haskell
parseMove :: String -> Dance
parseMove = \case
    's':(read->n)                     -> (rotator n  , mempty            )
    'x':(map read.splitOn "/"->n:m:_) -> (swapper n m, mempty            )
    'p':n:_:m:_                       -> (mempty     , Dual (swapper n m))
    _                                 -> error "No parse"
  where
    rotator :: Int -> Perm Int
    rotator n = P $ M.fromList [ (i, (i - n) `mod` 16) | i <- [0..15] ]
    swapper :: Ord a => a -> a -> Perm a
    swapper x y = P $ M.fromList [ (x, y), (y, x) ]
```

And then `foldMap` it on all of the lines:

```haskell
parse :: String -> Dance
parse = foldMap parseMove . splitOn ","
```

`foldMap :: (String -> Dance) -> [String] -> Dance` maps our parsing function
to create a bunch of `Dance`s, and then folds/composes them all together.

So that's basically just part 1!

```haskell
day16a :: String -> String
day16a = runDance . parse
```

Part 2 we can use `stimes :: Semigroup m => Int -> m -> m`, which does
*efficient* exponentiation-by-squaring.  If we use `stimes 1000000000`, it'll
compose the same item with itself one billion times by only doing about *30*
composition operations.  This makes Part 2 doable in reasonable time:

```haskell
day16b :: String -> String
day16b = runDance . stimes 1e9 . parse
```

If we naively "ran" the dance over and over again, we'd have to do one billion
operations.  However, using smart exponentiation-by-squaring with `stimes`, we
do the same thing with only about 30 operations!


### Day 16 Benchmarks

```
>> Day 16a
benchmarking...
time                 52.77 ms   (51.30 ms .. 54.36 ms)
                     0.996 R²   (0.988 R² .. 0.999 R²)
mean                 52.77 ms   (52.00 ms .. 54.01 ms)
std dev              1.793 ms   (1.059 ms .. 2.841 ms)

>> Day 16b
benchmarking...
time                 46.30 ms   (44.73 ms .. 47.83 ms)
                     0.996 R²   (0.988 R² .. 0.999 R²)
mean                 46.37 ms   (45.38 ms .. 47.64 ms)
std dev              2.250 ms   (1.500 ms .. 3.414 ms)
variance introduced by outliers: 13% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 17
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day17.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d17p]* / *[Code][d17g]* / *[Standalone][d17s]*

[d17p]: https://adventofcode.com/2017/day/17
[d17g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day17.hs
[d17s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day17.md

For Day 17 I used `Tape` again -- for the O(1) insertions.  (Even though moving
around is amortized O(n)).

```haskell
data Tape a = Tape { _tLefts  :: [a]
                   , _tFocus  :: a
                   , _tRights :: [a]
                   }
  deriving Show

unshift :: a -> Tape a -> Tape a
unshift y (Tape ls x rs) = Tape (x:ls) y rs

moveRight :: Tape a -> Tape a
moveRight (Tape ls x rs) = case rs of
    []    -> let l :| ls' = NE.reverse (x :| ls)
             in  Tape [] l ls'
    r:rs' -> Tape (x:ls) r rs'
```

The only difference between this motion and the previous motion is the periodic
boundary conditions of tape motion.  Before, if we went past the edge of the
tape, we'd return `Nothing`.  Here, however, we want to "cycle" around, so we
reverse the left-hand list and move our focus to the last item in the list.

With that in mind, we can write our stepping function:

```haskell
step :: Int -> Tape a -> a -> Tape a
step n t0 x = unshift x . moveC n $ t0
```

We expect the number of steps to take, the initial tape, and the item to add.
This will cycle the tape the given number of steps and then insert the desired
item.

Part 1 is then just applying this as a `foldl`:

```haskell
day17a :: Int -> Int
day17a n = head . _tRights
         $ foldl' (step n) (Tape [] 0 []) [1 .. 2017]
````

Part 2 can't really be done by iterating this process 50 million times.  One
thing we can leverage is the fact that since 0 is there from the beginning (at
position 0), we only need to keep track of all the items that are ever inserted
at position 1:

```haskell
day17b :: Int -> Int
day17b n = last
         . elemIndices @Int 1
         $ scanl jump 0 [1 .. 5e7]
  where
    jump i x = ((i + n) `mod` x) + 1
```

At each step, we "jump" the `n` steps from the current position, being sure to
`mod` by the current size of the tape.  `scanl` then gives us the position of
the cursor for all points in our process.  We then find all of the positions
where the function jumps to `1` using `elemIndices`, and find the last one.


### Day 17 Benchmarks

```
>> Day 17a
benchmarking...
time                 6.929 ms   (6.843 ms .. 6.994 ms)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 6.854 ms   (6.806 ms .. 6.909 ms)
std dev              133.4 μs   (101.1 μs .. 177.4 μs)

* parsing and formatting times excluded

>> Day 17b
benchmarking...
time                 1.016 s    (981.4 ms .. 1.041 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 1.019 s    (1.015 s .. 1.026 s)
std dev              6.700 ms   (2.171 ms .. 9.073 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 18
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day18.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d18p]* / *[Code][d18g]*

[d18p]: https://adventofcode.com/2017/day/18
[d18g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day18.hs
[d18s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day18.md



### Day 18 Benchmarks

```
>> Day 18a
benchmarking...
time                 5.350 ms   (5.241 ms .. 5.515 ms)
                     0.991 R²   (0.978 R² .. 0.998 R²)
mean                 5.166 ms   (5.061 ms .. 5.286 ms)
std dev              331.4 μs   (213.3 μs .. 538.5 μs)
variance introduced by outliers: 38% (moderately inflated)

>> Day 18b
benchmarking...
time                 131.4 ms   (129.6 ms .. 132.7 ms)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 133.1 ms   (132.2 ms .. 134.0 ms)
std dev              1.259 ms   (799.7 μs .. 1.698 ms)
variance introduced by outliers: 11% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 19
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day19.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d19p]* / *[Code][d19g]* / *[Standalone][d19s]*

[d19p]: https://adventofcode.com/2017/day/19
[d19g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day19.hs
[d19s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day19.md

Ever since discovering how fun `many` is in Day 18, I felt inspired to abuse it
again in Day 19.

In Day 19 we can use the search monad, `[]`, and combine it with `StateT` to
make what I call the "effectful search" monad, `StateT s []`.  I go over this a
bit in an [old blog post][statetlist] of mine.  An action in `StateT s []` is
an exploration down several paths, where each step could modify an internal `s`
state kept during the search.

[statetlist]: https://blog.jle.im/entry/unique-sample-drawing-searches-with-list-and-statet.html

In our case we are going to be searching through the cells of a grid, and our
state will be our current position and previous position.

I'm going to be using the *[linear][]* library's `V2 Int` type to represent a
point, mostly because it gives us a `Num` instance we can use (to add and
subtract points).

[linear]: http://hackage.haskell.org/package/linear

Any, here is our single search step:

```haskell
type Grid  = V.Vector (V.Vector Char)
type Point = L.V2 Int

neighborsOf :: Point -> [Point]
neighborsOf p0 = (+ p0) <$> [ L.V2 0 1, L.V2 0 (-1), L.V2 1 0, L.V2 (-1) 0 ]

follow :: Grid -> StateT (Point, Point) [] Char
follow g = get >>= \(p0, p1) -> do      -- last position, current position
    Just currChar <- return $ gridAt p1
    p2 <- case currChar of
        '+' -> lift $ neighbors p1
        _   -> return $ p1 + (p1 - p0)
    Just nextChar <- return $ gridAt p2
    guard $ p2       /= p0
    guard $ nextChar /= ' '
    put (p1, p2)
    return nextChar
  where
    gridAt (L.V2 x y) = (V.!? x) =<< g V.!? y
```

At each step, we:

1.  Get our current position
2.  Lookup the character at that position, which might fail if the coordinate
    is not in our grid.  If it fails, close off this branch.
3.  If it succeeds, fork into a branch for every potential new point:
    *   If the current character is `'+'`, we need to turn!  Fork off a new
        branch for every direction/neighbor.
    *   If the current character is anything else, we just move in a straight
        line.  Continue down one single branch with the new next point, in
        straight-line fashion. (Thanks, [Verlet][])
4.  Get the character at the new position.  Kill off the fork if the new
    character is out of bounds.
4.  Now kill off the current fork if:
    *   The new point is our previous location.  We don't want to go backwards.
    *   The new character is a blank line.  This means we reached a dead end.
5.  If we're still alive, update our state.
6.  Return the new character!

[Verlet]: https://en.wikipedia.org/wiki/Verlet_integration

And that's it!  One step!

And now, we can repeat this single step multiple times until we fail, using
`many :: Alternative f => f a -> f [a]`.  `many` will *repeat* the step as many
times as possible, *collect* all of the results, and *return* them in a list.
If we `many (follow g)`, we repeat `follow g` until we reach a dead end, and
then return all of the `Char`s that `follow g` emitted along the way.

```haskell
followToTheEnd :: Grid -> StateT (Point, Point) [] String
followToTheEnd g = ('|':) <$> many (follow g)
```

We add `('|':)` to the beginning of the result so we can account for the first
position's character.

And that's our full Day 19.  We can use `evalStateT :: StateT (Point, Point) []
a -> (Point, Point) -> [a]`, to get all of the successful paths (paths that are
followed to the end, using `many` in our case).  We get the first result using
`head`.  The result is a list of all characters emitted by the successful path.

```haskell
day19 :: Grid -> [Char]
day19 g = head . flip evalStateT p0 $ followToTheEnd g
  where
    p0      = (L.V2 x0 (-1), L.V2 x0 0)
    Just x0 = V.elemIndex '|' (g V.! 0)
```

Now all that is left is parsing and extracting the answers.

```haskell
day19a :: String -> String
day19a = filter isAlpha . day19 . parse

day19b :: String -> Int
day19b = length . day19 . parse

parse :: String -> V.Vector (V.Vector Char)
parse = V.fromList . map V.fromList . lines
```


### Day 19 Benchmarks

```
>> Day 19a
benchmarking...
time                 17.86 ms   (16.88 ms .. 19.71 ms)
                     0.952 R²   (0.884 R² .. 0.997 R²)
mean                 17.38 ms   (16.91 ms .. 19.13 ms)
std dev              1.843 ms   (778.4 μs .. 3.216 ms)
variance introduced by outliers: 51% (severely inflated)

* parsing and formatting times excluded

>> Day 19b
benchmarking...
time                 11.91 ms   (11.52 ms .. 12.53 ms)
                     0.992 R²   (0.984 R² .. 0.999 R²)
mean                 11.55 ms   (11.40 ms .. 11.79 ms)
std dev              504.0 μs   (339.0 μs .. 728.2 μs)
variance introduced by outliers: 17% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 20
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day20.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d20p]* / *[Code][d20g]* / *[Standalone][d20s]*

[d20p]: https://adventofcode.com/2017/day/20
[d20g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day20.hs
[d20s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day20.md

Day 20 starts out as a simple physics simulator/numerical integrator:

```haskell
type Point = L.V3 Int

data Particle a = P { _pAcc :: !a
                    , _pVel :: !a
                    , _pPos :: !a
                    }
  deriving (Functor, Foldable, Traversable, Show, Eq, Ord)

type System = [Particle Point]
```

Using the *[linear][]* package again, for `V3`, a 3-vector.  It's also
convenient to decide a `Particle` to contain a description of its acceleration,
velocity, and position.  Our whole system will be a list of `Particle Point`s.
Note that we parameterize `Particle` so that we can give useful higher-kinded
instances like `Functor` and `Traversable`.

Stepping the simulation ends up being just stepping every particle.
Interestingly enough, we can actually use `scanl (+) 0` (for `Traversable`) to
do the integration step:

```haskell
-- | scanl generalized to work on all Traversable
scanlT :: Traversable t => (b -> a -> b) -> b -> t a -> t b
scanlT = -- implementatation left as exercise, but I really wish this was
         -- already in base :|

step :: Num a => Particle a -> Particle a
step = scanlT (+) 0
```

This is because it replaces `_pAcc` with `0 + _pAcc`, and then it replaces
`_pVel` with `0 + _pAcc + _pVel`, and then finally replaces `_pPos` with `0 +
_pAcc + _pVel + _pPos` -- just like the problem asks!

For part 1, we can just `map step` a `System` several points, and then find
closest point:

```haskell
norm :: Point -> Int
norm = sum . fmap abs

day20a :: System -> Int
day20a = V.minIndex . V.fromList    -- hijacking minIndex from Vector
       . map (norm . _pPos)
       . (!! 1000)
       . iterate (map step)
```

However, we are really just looking for the asymptotic behavior.  In the long
run, the distance is dominated by the `|a| t^2` term, so we really just need
to look for the particle with the highest normed initial acceleration.

```haskell
day20a :: System -> Int
day20a = V.minIndex . V.fromList
       . (map . fmap) norm      -- [Particle Point] -> [Particle Int]
       . parse
```

The `Ord` instance of `Particle Int` is such that it sorts first by the `_pAcc`
field, then the `_pVel` field, then the `_pPos` field.  So it'll find first the
highest normed acceleration, and break ties using the highest normed velocity.
However, this tie breaking isn't actually sound -- there are situations where
this won't be true.  However, there were no ties in my data set so this method
was ok :)

For part 2, we can define a function that takes out all "duplicated" points,
using a frequency map and filtering for frequencies greater than 1:

```haskell
collide :: System -> System
collide s0 = filter ((`S.notMember` collisions) . _pPos) s0
  where
    collisions :: S.Set Point
    collisions = M.keysSet . M.filter @Int (> 1)
               . M.fromListWith (+)
               . map ((,1) . _pPos)
               $ toList s0
```

Now we just iterate `collide . map step`.

We can pick the thousandth element again, like we might have for part 1.
However, we can be a little smart with a stopping condition:

```haskell
day20b :: Challenge
day20b = show . length . fromJust . find stop
       . iterate (collide . map step)
       . parse
  where
    stop = (> 1000) . minimum . map (norm . _sPos)
```

Here, we iterate until the particle *closest* to the origin is greater than
a 1000-cube away from the origin.  Essentially, this is waiting until all of
the points clear a 2000-wide cube around the origin.  Thinking about the input,
there will be some particles that start out near the origin and start heading
*towards* the origin.  This condition will wait until the last of those
particles exits the origin cube, and check for the number of collisions then.

### Parsing

We can parse into `System` using really silly view patterns :)

```haskell
parse :: String -> System
parse = map parseLine . lines
  where
    parseLine :: String -> Particle Point
    parseLine (map(read.filter num).splitOn","->[pX,pY,pZ,vX,vY,vZ,aX,aY,aZ])
                = P { _pAcc = L.V3 aX aY aZ
                    , _pVel = L.V3 vX vY vZ
                    , _pPos = L.V3 pX pY pZ
                    }
    parseLine _ = error "No parse"
    num :: Char -> Bool
    num c = isDigit c || c == '-'
```


### Day 20 Benchmarks

```
>> Day 20a
benchmarking...
time                 13.35 ms   (13.00 ms .. 13.73 ms)
                     0.997 R²   (0.995 R² .. 0.999 R²)
mean                 13.13 ms   (13.02 ms .. 13.30 ms)
std dev              332.0 μs   (246.7 μs .. 438.6 μs)

>> Day 20b
benchmarking...
time                 23.47 ms   (22.97 ms .. 24.40 ms)
                     0.996 R²   (0.991 R² .. 1.000 R²)
mean                 23.43 ms   (23.27 ms .. 23.81 ms)
std dev              543.4 μs   (245.6 μs .. 917.3 μs)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 21
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day21.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d21p]* / *[Code][d21g]*

[d21p]: https://adventofcode.com/2017/day/21
[d21g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day21.hs
[d21s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day21.md



### Day 21 Benchmarks

```
>> Day 21a
benchmarking...
time                 56.76 μs   (56.32 μs .. 57.39 μs)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 57.10 μs   (56.40 μs .. 59.55 μs)
std dev              4.103 μs   (563.9 ns .. 8.648 μs)
variance introduced by outliers: 71% (severely inflated)

* parsing and formatting times excluded

>> Day 21b
benchmarking...
time                 1.652 s    (1.638 s .. 1.679 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 1.639 s    (1.635 s .. 1.648 s)
std dev              6.684 ms   (1.262 ms .. 8.760 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 22
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day22.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d22p]* / *[Code][d22g]*

[d22p]: https://adventofcode.com/2017/day/22
[d22g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day22.hs
[d22s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day22.md



### Day 22 Benchmarks

```
>> Day 22a
benchmarking...
time                 2.865 ms   (2.842 ms .. 2.907 ms)
                     0.997 R²   (0.990 R² .. 1.000 R²)
mean                 2.851 ms   (2.831 ms .. 2.906 ms)
std dev              105.0 μs   (55.90 μs .. 179.7 μs)
variance introduced by outliers: 21% (moderately inflated)

>> Day 22b
benchmarking...
time                 3.656 s    (3.593 s .. 3.693 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 3.649 s    (3.630 s .. 3.660 s)
std dev              17.52 ms   (7.052 ms .. 22.81 ms)
variance introduced by outliers: 19% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 23
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day23.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d23p]* / *[Code][d23g]*

[d23p]: https://adventofcode.com/2017/day/23
[d23g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day23.hs
[d23s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day23.md



### Day 23 Benchmarks

```
>> Day 23a
benchmarking...
time                 173.9 ms   (170.3 ms .. 176.5 ms)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 170.9 ms   (169.3 ms .. 172.2 ms)
std dev              2.285 ms   (1.599 ms .. 3.091 ms)
variance introduced by outliers: 12% (moderately inflated)

>> Day 23b
benchmarking...
time                 8.928 ms   (8.810 ms .. 9.136 ms)
                     0.999 R²   (0.997 R² .. 1.000 R²)
mean                 8.763 ms   (8.691 ms .. 8.836 ms)
std dev              192.9 μs   (122.0 μs .. 313.2 μs)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 24
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day24.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d24p]* / *[Code][d24g]*

[d24p]: https://adventofcode.com/2017/day/24
[d24g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day24.hs
[d24s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day24.md



### Day 24 Benchmarks

```
>> Day 24a
benchmarking...
time                 1.308 s    (1.270 s .. 1.365 s)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 1.349 s    (1.329 s .. 1.382 s)
std dev              31.47 ms   (4.417 ms .. 40.29 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded

>> Day 24b
benchmarking...
time                 990.7 ms   (973.0 ms .. 1.005 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 981.0 ms   (970.8 ms .. 986.3 ms)
std dev              7.567 ms   (2.232 ms .. 10.15 ms)
variance introduced by outliers: 19% (moderately inflated)

* parsing and formatting times excluded
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*



Day 25
------

<!--
This section is generated and compiled by the nix derivation at ./site/default.nix from the the file
`./reflections/2017/day25.md`.  If you want to edit this, edit that file instead!
-->

*[Top](#)* / *[Prompt][d25p]* / *[Code][d25g]*

[d25p]: https://adventofcode.com/2017/day/25
[d25g]: https://github.com/mstksg/advent-of-code/blob/main/2017/AOC2017/Day25.hs
[d25s]: https://github.com/mstksg/advent-of-code/blob/main/reflections/2017/day25.md



### Day 25 Benchmarks

```
>> Day 25a
benchmarking...
time                 1.055 s    (1.036 s .. 1.065 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 1.078 s    (1.068 s .. 1.089 s)
std dev              12.40 ms   (5.422 ms .. 17.09 ms)
variance introduced by outliers: 19% (moderately inflated)
```

*(Code benchmarked might be different than the code
described in the reflection writeup)*


