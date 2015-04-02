# `ad` Add declaration

Add a `declare` for the current top-level form.

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/add-declaration.gif)

Finds the name of the current `def`/`defn`/etc, then inserts a new `(declare <name>)`. The position is either before any other declare statements, or right after the namespace declaration.
