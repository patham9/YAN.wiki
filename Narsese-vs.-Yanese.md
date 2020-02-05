YAN's syntax is fully compatible with OpenNAR's: https://github.com/opennars/opennars/wiki/Narsese-Grammar-(Input-Output-Format)
Most of Narsese is supported by YAN.
Major difference: Custom truth values are added by appending {0.0 0.9} instead of %0.0;0.9%

Also: YAN does not need commas, doesn't distinguish between < and (, and supports infix format.
So <(|,a,b) --> M>. can be written as <(a | b) --> M>.
Inheritance can also be written with ":", leading to the possibility for more comfortable input like: ((a | b) : M).
Note: Spaces cannot be omitted, so ((a|b):M). is invalid.