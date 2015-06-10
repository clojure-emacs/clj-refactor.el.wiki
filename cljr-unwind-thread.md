# `uw` Unwind thread

To start out enter:

```clj
(map square (filter even? [1 2 3 4 5]))
```

Put your cursor in front of the s-exp, and call `cljr-thread-last-all`:

```clj
(->> [1 2 3 4 5]
     (filter even?)
     (map square))
```
If we think we went to far we can place the cursor somewhere inside the thread form and hit `cljr-unwind-thread` and we'll get:

```clj
(->> (filter even? [1 2 3 4 5])
     (map square))
```

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/unwind-thread.gif)

There's also [clj-unwind-all](cljr-unwind-all) if we wanted to undo all the threading, instead of just one level.
