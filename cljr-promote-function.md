# `pf` Promote function


## Promote function literal to anonymous function

Given this:

```clj
(map #(-> % (str "!") symbol) '[aww yeah])
```
And I place my cursor on `symbol` and do `cljr-promote-function` and rename `%` to `sym`:

```clj
 (map (fn [sym] (-> sym (str "!") symbol)) '[aww yeah])
```

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/promote-fn-literal.gif)

With a prefix it will promote the function literal all the way to a defn.

## Promote anonymous function to defn

Given this:

```clj
 (map (fn [sym] (-> sym (str "!") symbol)) '[aww yeah])
```

And I place my cursor on `symbol` and do `cljr-promote-function` and call the fn `shout-it!`

```clj
(defn shout-it!
  [sym]
  (-> sym (str "!") symbol))

(map shout-it! '[aww yeah])
```

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/promote-fn.gif)
