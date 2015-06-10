# `rd` Remove debug functions

Removes invocations of a predefined set of functions from the namespace.  Which functions are removed is controlled by the variable `cljr-debug-functions`.  Its default value is
`"println,pr,prn"`.
