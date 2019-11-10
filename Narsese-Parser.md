The Narsese parser has been finished as a prototype in Python, the C implementation will be built from it:

```
#YAN parse_narsese: Narsese string -> preprocess() -> MinimalNarsese string -> tokenize() -> tokens -> prefix_transform() -> tokens in S expression order -> build_binary_tree() -> binary tree encoded in array

def preprocess(narsese):
    #replace commans with spaces, and the multi-char copula with single-char representations: --> with :, =/> with $, &/ with ,, &| with ;, and the ExtSet/IntSet as a copula representation: [ with (', { with (", also "<" to "(" and ">" to ")"
    narsese = [a for a in narsese.replace(","," ").replace("-->",":").replace("=/>","$").replace("&/",",").replace("&|",";").replace("[","(' ").replace("{",'(" ').replace("}",")").replace("]",")").replace("<","(").replace(">",")")]
    narsese_expanded = [" " for a in range(len(narsese)*2)] #expanded array with spaces for tokenization, has at most 2 times the amount of chars as original
    k=0
    for i in range(len(narsese)):
        opener_closer = False
        if narsese[i] == "(" or narsese[i] == ")":
            k+=1
            opener_closer = True
        narsese_expanded[k] = narsese[i]
        if opener_closer:
            k+=1
        k+=1
    narsese = "".join(narsese_expanded) #comes for free in C as strings are arrays there anyway
    return narsese

def tokenize(narsese):
    return [a for a in narsese.split(" ") if len(a)>0]

def skip_compound(tokens, i):
    parenthesis_cnt = 0 #incremented for each (, decremented for each ), count will be zero after the compound again
    while i<len(tokens):
        if tokens[i] == "(":
            parenthesis_cnt += 1
        if tokens[i] == ")":
            parenthesis_cnt -= 1
        if parenthesis_cnt==0:
            return i+1
        i+=1
    return i

def prefix_transform(tokens, copulas):
    for i in range(len(tokens)-2): #translates to C for loop directly
        if tokens[i] == "(":   #see if it's in prefix form
            if tokens[i+1] in copulas:
                continue
            #it's not a copula, so its in infix form, we need to find its copula and put it before tokens[i+1]
            i2 = skip_compound(tokens, i+1)
            if i2<len(tokens):
                #1. backup copula token
                copula = tokens[i2]
                #2. shift all tokens forward up to copula position and set the copula to be at i+1 instead
                j = i2
                while j>=i+2: #replace with the more higher-level C for loop for(j=i+2, j<=i2, j++), python while's are no good
                    tokens[j] = tokens[j-1]
                    j-=1
                tokens[i+1] = copula
    return tokens
    
def build_binary_tree(bintree, tokens, i1, tree_index):
    if tokens[i1] == "(":
        icop = i1+1
        #firs argument is given by the copula
        i1 = i1+2
        #second argument has to be searched for
        i2 = skip_compound(tokens, i1)
        bintree[tree_index-1] = tokens[icop]
        if i1<len(tokens):
            build_binary_tree(bintree, tokens, i1, tree_index*2) #parent of tree_index
        if i2<len(tokens):
            build_binary_tree(bintree, tokens, i2, tree_index*2+1)
    else:
        bintree[tree_index-1] = tokens[i1]

def parse_narsese(narsese):
    #copulas in C just an array with size of the ASCII table, each value is key/index and value at the same time, a cheap hashmap!
    copulas = ["&", #extensional intersection
               "|", #intensional intersection
               ",", #sequence from &/
               ";", #parallel conjunction from &|
               ":", #inheritance from -->
               "$", #pred. implication from =/>
               ",", #sequence from &/
               ";", #parallel conjunction from &|
               "'", #intensional set copula from [
               '"', #extensional set copula from ]
               "/", #extensional image copula
               "\\", #intensional image copula (it's still single ASCII char, this is just python escape!)
               '.'] #element "copula" to support more than 2 elements in sets and sequences  
    print "Narsese:\t\t", narsese
    preprocessed_narsese = preprocess(narsese)
    print "Minimal Narsese:\t", preprocessed_narsese
    tokens = tokenize(preprocessed_narsese)
    print "Tokens:\t\t\t", " ".join(tokens)
    tokens_prefix = prefix_transform(tokens, copulas)
    print "Tokens in prefix order:\t", " ".join(tokens_prefix)
    MAX_COMPOUND_SIZE = 50
    bintree = ["_" for a in range(MAX_COMPOUND_SIZE)] #a tree can simply be represented as an array! :)
    build_binary_tree(bintree, tokens_prefix, 0, 1)
    print "Binary tree:\t\t", "[" + " ".join(bintree) + "]"

parse_narsese("<(<$sth --> (&,[furry,meowing],animal)> &| <a --> b>) =/> <$sth --> [good]>>")

Output:
Narsese:		<(<$sth --> (&,[furry,meowing],animal)> &| <a --> b>) =/> <$sth --> [good]>>
Minimal Narsese:	 (  (  ( $sth :  ( &  ( ' furry meowing )  animal )  )  ;  ( a : b )  )  $  ( $sth :  ( ' good )  )  )                                        
Tokens:			( ( ( $sth : ( & ( ' furry meowing ) animal ) ) ; ( a : b ) ) $ ( $sth : ( ' good ) ) )
Tokens in prefix order:	( $ ( ; ( : $sth ( & ( ' furry meowing ) animal ) ) ( : a b ) ) ( : $sth ( ' good ) ) )
Binary tree:		[$ ; : : : $sth ' $sth & a b _ _ good ) _ _ ' animal _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ furry meowing _ _ _ _ _ _ _ _ _ _ _ _ _]
```