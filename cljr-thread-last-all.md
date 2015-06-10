# `tl` Thread last all

Start with:

```clj
(map square (filter even? [1 2 3 4 5]))
```

Put your cursor in front of the s-exp, and call `cljr-thread-last-all`:

```clj
(->> [1 2 3 4 5]
     (filter even?)
     (map square))
```

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/thread-last-all.gif)

There is a corresponding [cljr-thread-first-all](cljr-thread-first-all) as well.

To revert this, there's [cljr-unwind](cljr-unwind) to unwind one step at a time. Or
there's [cljr-unwind-all](cljr-unwind-all) to unwind the entire expression at once.
