# `cc` Cycle surrounding collection

## Note: as of version 2.3.0 this function has been removed, use the improved "convert collection" functions in clojure-mode instead:
https://github.com/clojure-emacs/clj-refactor.el/wiki/clojure-convert-to-collection-type

****

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/cycle-coll.gif)

Cycle the collection at point between list, map, vector and set literals. 

With point at the `|`:

```clj
(:bar 'baz)
```

cycles to

```clj
{:bar 'baz}
```

then

```clj
[:bar 'baz]
```

then

```clj
#{:bar 'baz}
```

and back around again.
