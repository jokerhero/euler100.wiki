I originally wrote this very brute forced, and not thinking about efficiency.
Then I re-wrote it with in a more concise manner that did not require any special objects.
The known issues with it is that it is O(n) and that it could break if using larger values as I am using int instead of long.

I could re-write using sums and reduce the overall computation to O(1).
This would look something like sums of 3's and sums of 5's minus sums of 15's.