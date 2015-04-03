# `ci` Cycle between if and if-not

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/cycle-if.gif)

This command finds the closest `if` or `if-not` up the syntax tree and toggles it. It also transposes the "else" and "then" branches, keeping the semantics the same as before. It errors for "if" statements with no "else" branch.