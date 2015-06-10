# `fe` Create function from example

When you have a function in mind that you eventually want to create you can just type out its signiture as it is used, for example:

```clojure
(defn my-lovely-fn [some-param]
  (let [foo (util-fn some-param)]
    (other-fn some-param foo)))
```

Then invoking create function stub from example `fe` will create the appropriate stub for you:

```clojure
(defn- other-fn [some-param foo]
  )

(defn my-lovely-fn [some-param]
  (let [foo (util-fn some-param)]
    (other-fn some-param foo)))
```

In case your params for the new function are not symbols the feature will replace them with a generated param name:

```clojure
(defn- other-fn [some-param arg1]
  )

(defn my-simple-fn [some-param]
  (other-fn some-param (util-fn some-param)))
```

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/create-fn-from-example.gif)
