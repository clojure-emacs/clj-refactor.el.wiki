# `il` Introduce let

Place the current form inside a new `let` form.

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/introduce-let.gif)

Given this:

```clj
(defn handle-request
  {:status 200
   :body (find-body abc)})
```

With the cursor in front of `(find-body abc)`, I do `cljr-introduce-let`:

```clj
(defn handle-request
  {:status 200
   :body (let [X (find-body abc)]
           X)})
```

Now I have two cursors where the `X`es are. Just type out the name,
and press enter. Now, this is probably not where you wanted the `let` to be. Next step is [`el` Expand let](cljr-expand-let).
