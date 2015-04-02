# `ai` Add import to namespace declaration

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/add-import.gif)

Adds an `(:import )` clause to the namespace declaration if necessary, then lets you type out your import in a highlighted field. Tab out of the field to jump back to where you were. If `cljr-auto-clean-ns` is true (the default), the namespace is cleaned up afterwards. Likewise for `cljr-auto-sort-ns`, which sorts it.