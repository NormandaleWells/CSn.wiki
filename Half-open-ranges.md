Half-open ranges allow you to treat loops consistently in languages that use 0-based arrays (which is every language in common use today).

Consider the canonical loop for processing all the elements of an array:
```
for (int i = 0; i < A.length; i++)
```
Note that we do not do this:
```
// No one does it this way
for (int i = 0; i <= A.length-1; i++)
```
However, many programmers (and programming texts) tend to process a portion of an array like this:
```
// Process elements from lo to hi (inclusive)
for (int i = lo; i <= hi; i++)
```
where `hi` is included in the range.  For some reason, when switching from processing a full array to processing a portion of an array, many programmers switch to defining a range so that the upper end is included; that is, form a half-open range to a closed range.

Experience shows that this inconsistency is the cause of many off-by-one defects.  It is better to always treat array sub-ranges as half-open arrays.  This experience is reflected in, for example, the C++ standard library and Python's use of array sub-ranges.

Let's introduce some notation here.  A half-open range - one which does not include the higher endpoint - is denoted by `[lo,hi)`.  The `[` indicates that the lower number is part of the range, and the `)` indicates that the upper end is not included.  A closed range - one that does include the upper bound - is denoted by `[a,b]`.

Consider the common case of splitting an array in half and processing the two halves separately.  Using a closed range, we get:
```
// Process [lo,hi] in two parts
integer mid = lo + (hi - lo) / 2
process(lo, mid)
process(mid+1, hi)
```

