Algorithm – Encryption
Step 1: Remove Spaces

Remove all spaces from the given string.

s ← remove spaces from s

Let:

L ← length(s)
Step 2: Calculate Grid Dimensions

Find the square root of L.

L
	​


rows ← floor(√L)
cols ← ceil(√L)

If:

rows × cols < L

then:

rows ← rows + 1

This ensures enough cells exist to store all characters.

Step 3: Create the Grid

Write the characters of the string row by row into a grid having:

rows rows
cols columns

Example:

haveaniceday

Grid:

have
anic
eday
Step 4: Read Column-wise

For each column:

Read characters from top to bottom.
Skip positions outside the string length.
Form a word for that column.

Example:

Column 1 → hae
Column 2 → and
Column 3 → via
Column 4 → ecy
Step 5: Generate Encrypted Message

Join all column words with spaces.

hae and via ecy

Return the encrypted string.

Pseudocode
Algorithm Encryption(s)

Remove spaces from s

L ← length(s)

rows ← floor(√L)
cols ← ceil(√L)

If rows × cols < L
    rows ← rows + 1

result ← empty list

For col ← 0 to cols - 1

    word ← ""

    For row ← 0 to rows - 1

        index ← row × cols + col

        If index < L
            word ← word + s[index]

    Add word to result

Return Join(result, " ")

End Algorithm
Dry Run
Input
haveaniceday
Length
L = 12
Grid Size
rows = 3
cols = 4
Grid
have
anic
eday
Column Reading
hae
and
via
ecy
Output
hae and via ecy
Complexity Analysis
Time Complexity
O(L)

Each character is visited once.

Space Complexity
O(L)
