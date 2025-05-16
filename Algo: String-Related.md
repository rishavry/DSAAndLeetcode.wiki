* A <b>string-related algorithm</b> is a one that deals with <b>answering questions related to strings</b>.

* There are <b>4 significant</b> string-related algorithms: <b>Robin-Karp, Huffman coding, Boyer-Moore, & Knuth–Morris–Pratt</b>.

### Robin-Karp

* <b>Robin-Karp</b> is an algorithm used to find <b>occurrences of a substrings</b> in a given string. It relies on a <b>rolling hash function</b>, which is essentially a hash-function <b>applied to each substring</b> of the string, and whenever the value results in the <b>same value</b> as that of the <b>target-substring</b>, the <b>characters</b> of the substring are <b>checked</b>; if the characters of the substring <b>match</b>, then an <b>occurrence has been found</b>.

### Huffman coding

* <b>Huffman coding</b> is a <b>lossless string-data compression algorithm</b> that assigns either fixed or variable length <b>codes to characters</b> based on their <b>frequency of occurrence</b> in the string. 

### Boyer-Moore

* <b>Boyer-Moore</b> is an algorithm used to <b>search</b> for a <b>substring</b> inside a <b>string</b>. It’s <b>smarter</b> than checking <b>every position one by one</b>— it <b>skips</b> ahead using <b>clever rules</b>, specifically the <b>Bad Character Rule</b> and the <b>Good Suffix Rule</b>.

### Knuth–Morris–Pratt

* <b>Knuth–Morris–Pratt</b> is an algorithm used to find <b>occurrences of a substrings</b> in a given string. This algorithm identifies <b>repeated substrings</b> and then uses this information to <b>efficiently skip comparisons</b> during the search. 