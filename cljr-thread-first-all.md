# `tf` Thread first all

Rewrite the form following point to use the `->` (thread first) macro.

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/thread-first-all.gif)

There is a corresponding [cljr-thread-last-all](cljr-thread-last-all) as well.

To revert this, there's [cljr-unwind](cljr-unwind) to unwind one step at a time. Or there's [cljr-unwind-all](cljr-unwind-all) to unwind the entire expression at once.
