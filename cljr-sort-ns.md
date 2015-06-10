# `sn` Sort ns

Sort `:require`, `:use` and `:import` clauses of the ns form.

![](https://raw.githubusercontent.com/clojure-emacs/clj-refactor.el/master/examples/sort-ns.gif)


## Changing the way the ns declaration is sorted

By default sort ns, `sn`, will sort your ns declaration alphabetically. You can
change this by setting `cljr-sort-comparator` in your clj-refactor
configuration.

Sort it longer first:

```el
(setq cljr-sort-comparator 'cljr--string-length-comparator)
```

Or you can use the semantic comparator:

```el
(setq cljr-sort-comparator 'cljr--semantic-comparator)
```

The semantic comparator sorts used and required namespaces closer to the
namespace of the current buffer before the rest. When this is not applicable it
falls back to alphabetical sorting.

For example the following namespace:

```clj
(ns foo.bar.baz.goo
  (:require [clj-time.bla :as bla]
            [foo.bar.baz.bam :refer :all]
            [foo.bar.async :refer :all]
            [foo [bar.goo :refer :all] [baz :refer :all]]
            [async.funkage.core :as afc]
            [clj-time.core :as clj-time]
            [foo.async :refer :all])
  (:import (java.security MessageDigest)
           java.util.Calendar
           [org.joda.time DateTime]
           (java.nio.charset Charset)))
```

will be sorted like this:

```clj
(ns foo.bar.baz.goo
  (:require [foo.bar.baz.bam :refer :all]
            [foo.bar.async :refer :all]
            [foo.async :refer :all]
            [foo [bar.goo :refer :all] [baz :refer :all]]
            [async.funkage.core :as afc]
            [clj-time.bla :as bla]
            [clj-time.core :as clj-time])
  (:import (java.nio.charset Charset)
           (java.security MessageDigest)
           java.util.Calendar
           [org.joda.time DateTime]))
```

The `cljr-sort-comparator` variable also enables you to write your own
comparator function if you prefer. Comparator is called with two elements of the
sub section of the ns declaration, and should return non-nil if the first
element should sort before the second.
