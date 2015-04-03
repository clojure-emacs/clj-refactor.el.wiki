# `el` Expand let

Find the closest `let` and move it up one level in the syntax tree.

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/expand-let.gif)

Given I have my cursor at `find-body` here:

```clj
(defn handle-request
  {:status 200
   :body (let [body (find-body abc)]
           body)})
```

I do `cljr-expand-let`, and the `let` form is moved up:

```clj
(defn handle-request
  (let [body (find-body abc)]
    {:status 200
     :body body}))
```

It also replaces identical entries in the newly embraced body:

```clj
(defn create-entity
  {:created-at (let [date (Date.)]
                 date)
   :updated-at (Date.)})

```

turns into:

```clj
(defn create-entity
  (let [date (Date.)]
    {:created-at date
     :updated-at date}))
```