# Overall idea
It is known that the ability of CPP is sort of weak, however, it does support FP to some extend, e.g. you can pass a macro name to another macro.

```
#define E(...) __VA_ARGS__ //Identity macro
#define N(...) //Zero macro
#define __test(something,k,...) k(do something)
#define _test(something,...) __test(something,E)
_test(testit) // => __test(testit,E) => E(do testit) => do testit
_test(E(N,N)) // => __test(N,N,E) => N(do N) =>
//The result is eaten!
```

This is just a handy trick to construct a zero point of our _test macro.
However, even though it seems possible to implement CAR, CDR, ... using C macro, LAMBDA seems impossible to be implemented.
Therefore, I come up with the idea to first implement a LISP interpreter that does not support LAMBDA, then write a LISP self-interpreter on it. See this:

```
//Line 176, csp.h
#define $zipped_eval(e,a) COND(\
        (ATOM e (EVAL_e $zipped_assoc(e,a)))    \
        (ATOM SAFE_CAR e \
         COND(($eq(SAFE_CAR e (quote))EVAL_e(SAFE_CAR SAFE_CDR e))  \
              ($eq(SAFE_CAR e (atom)) (EVAL_e ATOM DELAY_INT_23($zipped_eval_R)() (SAFE_CAR SAFE_CDR e,a))) \
              ($eq(SAFE_CAR e (eq)) (EVAL_e $eq( DELAY_INT_25($zipped_eval_R)() (SAFE_CAR SAFE_CDR e,a) DELAY_INT_25($zipped_eval_R)() (SAFE_CAR SAFE_CDR SAFE_CDR e,a)))) \
              ($eq(SAFE_CAR e (car)) (EVAL_e SAFE_CAR DELAY_INT_23($zipped_eval_R)() (SAFE_CAR SAFE_CDR e,a))) \
              ($eq(SAFE_CAR e (cdr)) (EVAL_e SAFE_CDR DELAY_INT_23($zipped_eval_R)() (SAFE_CAR SAFE_CDR e,a))) \
              ($eq(SAFE_CAR e (cons)) (EVAL_e CONS DELAY_INT_23($zipped_eval_R)() (SAFE_CAR SAFE_CDR e,a) DELAY_INT_23($zipped_eval_R)() (SAFE_CAR SAFE_CDR SAFE_CDR e,a))) \
              ((T)(EVAL_e DELAY_INT_23($zipped_eval_R)()(($zipped_assoc(SAFE_CAR e,a) EVAL_e SAFE_CDR e),a))) \
                 )                                                      \
                )                                                       \
        ($eq(SAFE_CAR SAFE_CAR e (label)) (EVAL_e DELAY_INT_23($zipped_eval_R)() (CONS SAFE_CAR SAFE_CDR SAFE_CDR SAFE_CAR e SAFE_CDR e,CONS (SAFE_CAR SAFE_CDR SAFE_CAR e SAFE_CAR e) a))) \
        ($eq(SAFE_CAR SAFE_CAR e (lambda))\
        (DELAY_INT_26(EVAL_e_R)() DELAY_INT_23($zipped_eval_R)()(\
        EVAL_e(EVAL_e(EVAL_e(EVAL_e(SAFE_CAR SAFE_CDR SAFE_CDR SAFE_CAR e)))),\
        EVAL_e(APPEND DELAY_INT_13($pair_R)()(EVAL_e(EVAL_e(EVAL_e(SAFE_CAR SAFE_CDR SAFE_CAR e)))\
                                              (DELAY_INT_19($zipped_evlis_R)()(EVAL_e(_e EVAL_e(SAFE_CDR e)), a)))a)))\
        )                                                               \
)
```

This is a common LISP self-interpreter, written in a sort of weird form that interpreter A (in fact, it is original CPP + some macro definitions) accepts.

The usage of interpreter A is quite clear in the example above:

```
SAFE_CAR xxxx // Original LISP: (car xxx)
SAFE_CDR xxxx // Original LISP: (cdr xxx)
.....
$pair(xxxx) // Original LISP: (pair xxx)
// Be aware of the $ and the bracket
$eq(xxxx) // Original LISP: (eq xxxx)
.....
$zipped_assoc(a,b) // Original LISP: (assoc a b)
....
//NOTE that the notation of COND is different from the idioms above, this primitive is special itself, too.
COND(a b) // Original LISP: (cond a b)
```

It is important that, it seems that on CPP there is no way to implement short-circuit condition and COND have to expand every branches first, then choose from it. This means that usually most of the branch expressions are completely illegal, so every primitives used in interpreter A should not cause error or expand to unmatched brackets if illegal input is given. They have to output some nonsense with matching brackets, not to disturb the macro expansion process, and then be eaten by the expansion of COND.