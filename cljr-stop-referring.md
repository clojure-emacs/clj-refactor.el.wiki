# `sr` Stop referring

Remove the `:refer` clause from the dependency vector at point, replacing any occurrences of the referred symbols with fully qualified symbols or using the prefix from the `:as` clause.

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/stop-referring.gif)

Stop referring supports replacing `:refer :all` with an alias:

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/cljr-sr-refer-all.gif)
