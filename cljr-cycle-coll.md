# `cc` Cycle surrounding collection type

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