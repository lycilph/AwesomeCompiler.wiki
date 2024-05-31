```
Grammer: "Grammar" STRING
         "Productions" Production*
         "Lexer" Rule*
         EOF

Production:    IDENTIFIER Alternation\
Alternation:   Concatenation ("|" Concatenation)\
Concatenation: Star*\
Star:          Plus "*"\
Plus:          Optional "+"\
Optional:      Primary "?"\
Primary:       RULE\
             | "(" Alternation ")"

Rule: IDENTIFIER "string" ("->" "skip")?
```