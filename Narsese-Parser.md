## Approach

This Narsese parser, instead of a general grammar based parsing approach, parses by first transforming the Narsese into S-expression format:
1. First the Narsese is preprocessed, so that it can be tokenized with space separation.
2. Then the token order is changed such that the operators in infix order appear in prefix order.
3. Then a binary tree, encoded as an array is constructed from left to right.

Compared to OpenNARS parser:
+ The parser supports copulas to appear in infix order.
It does not need (though supports) <> parentheses for statements, and does not need commas, so (a --> (b & c)) is fine, which I find more readable.
+ The parser does not construct expensive objects for individual subterms.

Compared to ALANN parser:
- The parser is not automatically constructed from a grammar definition.

Compared to both:
+ The parser encodes compound terms as an array, allowing for unmatched efficiency in processing compounds for inference.

## Performance
Average parsing speed for parsing "<(<$sth --> (&,[furry,meowing],animal)> &| <a --> b>) =/> <$sth --> [good]>>" as tested on November 30:
2.7us in YAN
15.4us in OpenNARS
80us in ALANN

## Prototype
see https://github.com/patham9/YAN/blob/master/src/Encode.c for the current implementation.
The original parser implementation prototype in Python, for completeness: https://gist.github.com/patham9/6cf8173a0b631a3a3a960d1573d3a4ca