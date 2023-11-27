# Available refactorings

 - `ad`: [add declaration for current top-level form](cljr-add-declaration)
 - `ai`: [add import to namespace declaration, then jump back](cljr-add-import-to-ns)
 - `am`\*: [add a missing libspec](cljr-add-missing-libspec)
 - `ap`\*: [add a dependency](cljr-add-project-dependency) to your `project.clj` and hotload into the repl.
 - `ar`: [add require to namespace declaration, then jump back](cljr-add-require-to-ns) (see optional setup)
 - `as`\*: [Add stub(s)](cljr-add-stubs) for the interface at point
 - `au`: [add "use" to namespace declaration, then jump back](cljr-add-use-to-ns)
 - `cc`\*\*\*: ~~[cycle surrounding collection type](cljr-cycle-coll)~~
 - [convert to collection type](clojure-convert-to-collection-type)
 - `ci`\*\*: [cycle between `if` and `if-not`](cljr-cycle-if)
 - `cn`\*: [Clean namespace](cljr-clean-ns) form
 - `cp`\*\*: [cycle privacy of `defn`s and `def`s](cljr-cycle-privacy)
 - `dk`: [destructure keys](cljr-destructure-keys)
 - `ec`: [extract constant](cljr-extract-constant)
 - `ed`: [extract def](cljr-extract-def)
 - `ef`\*: [extract function](cljr-extract-function)
 - `el`: [expand let](cljr-expand-let)
 - `fe`: [create function from example stub](cljr-create-fn-from-example)
 - `fu`\*: [find usages](cljr-find-usages)
 - `hd`\*: [hotload dependency](cljr-hotload-dependency)
 - `il`: [introduce let](cljr-introduce-let)
 - `is`\*: [inline symbol](cljr-inline-symbol)
 - `mf`: [move one or more forms](cljr-move-form) to another namespace, `:refer` any functions
 - `ml`: [move to let](cljr-move-to-let)
 - `pc`: run [project clean functions](cljr-project-clean) on the whole project
 - `pf`\*: [promote function](cljr-promote-function) literal to fn, or fn to defn
 - `rf`\*: [rename file or dir](cljr-rename-file-or-dir) updating any affected files
 - `rl`*: [remove let](cljr-remove-let), inline all variables and remove the let form
 - `rs`\*: [rename symbol](cljr-rename-symbol)
 - `sc`: [show the changelog](cljr-show-changelog), to learn about recent changes
 - `sp`: [sort project dependencies](cljr-sort-project-dependencies) found in `project.clj`
 - `sr`: [stop referring](cljr-stop-referring) (removes `:refer [...]` from current require, fixing references)
 - `tf`\*\*: [wrap in thread-first (->)](cljr-thread-first-all)  and fully thread
 - `th`\*\*: [thread](cljr-thread) another expression
 - `tl`\*\*: [wrap in thread-last (->>)](cljr-thread-last-all) and fully thread
 - `ua`\*\*: [fully unwind](cljr-unwind-all) a threaded expression
 - `up`: [update project dependencies](cljr-update-project-dependencies) (lein only)
 - `uw`\*\*: [unwind a threaded expression](cljr-unwind-thread)
 - `?`: [describe refactoring](cljr-describe-refactoring)
 - `hh`: [parent menu for hydra menus](Hydra)
 - `hn`: [hydra menu namespace related refactorings](hydra-ns)
 - `hc`: [hydra menu for code refactorings](hydra-code)
 - `hp`: [hydra menu for project related refactorings](hydra-project)
 - `ht`: [hydra menu for top level form refactorings](hydra-top-level)
 - `hs`: [hydra menu for features related to clj-refactor itself](hydra-self)

\*: These functions require an active repl connection and our middleware.

\*\*: These functions got moved to Clojure mode but aliased here with the usual memnonics.

\*\*\*: These functions got removed as an improved version was added to Clojure mode.

A cheatsheat is available [here](http://www.cheatography.com/bilus/cheat-sheets/clj-refactor/) ([pdf version](http://www.cheatography.com/bilus/cheat-sheets/clj-refactor/pdf/)).

These functions are available, but used so rarely they're not given a keybinding default:

- `cljr-reify-to-defrecord`\* replace a call to reify with a call to a defrecord constructor.
- `cljr-version` Display version information for clj-refactor and the refactor-nrepl middleware.
- `cljr-toggle-debug-mode` When something isn't working as intended debug mode can be toggled to get some more information about what's going on.

# Customization

To take a look at the available settings do: `M-x customize-group <RET> cljr <RET>`

# Misc features

## Magic requires

Common namespace shorthands are automatically required when you type
them:

For instance, typing `(io/)` adds `[clojure.java.io :as io]` to the requires.

- `io` is `clojure.java.io`
- `set` is `clojure.set`
- `str` is `clojure.string`
- `walk` is `clojure.walk`
- `zip` is `clojure.zip`

This behavior is provided by `cljr-slash` using the `suggest-libspec` middleware op, which provide completion candidates for unknown aliases in a namespace by suggesting existing aliases from the project codebase. The suggestions are aware of both the language context of the file (clj,cljs,cljc), as well as any language context specified by a surrounding reader conditional. The suggestions are augmented with user mappings from the `cljr-magic-require-namespaces` described below.

Previously this feature was provided by the `namespace-aliases` middleware, which is not aware of language contexts, and prompted for language context if the current file is cljs or cljc before presenting candidate alias resolutions. To revert to the older behavior disable the `cljr-slash-uses-suggest-libspec` flag. At some point this flag will be deprecated so `suggest-libspec` is the only option, so please report any issues with the new libspec completion mechanism.

The namespaces in `cljr-magic-require-namespaces` act like seed values, but once you start writing your own aliases those will be used as candidates in addition to the seed values.  Note that since the result of looking up an alias in the project itself is considered to be more current, `cljr-magic-require-namespaces` is never consulted if the alias lookup in the project provides a hit.

You can turn this off with:

```el
(setq cljr-magic-requires nil)
```

or set it to `:prompt` if you want to confirm before it inserts a missing libspec.

## Automatic insertion of namespace declaration

When you open a blank `.clj`-file, clj-refactor inserts the namespace declaration for you.

It will also add the relevant `:use` clauses in test files, normally using `clojure.test`, but if you're depending on *midje* or *expectations* in your `project.clj` it uses that instead.

Prefer to insert your own ns-declarations? Then:

```el
(setq cljr-add-ns-to-blank-clj-files nil)
```

## Tweaks to paredit

With clj-refactor enabled, any keybindings for `paredit-raise-sexp` is
replaced by `cljr-raise-sexp` which does the same thing - except it
also removes any `#` in front of function literals and sets.

# More stuff to check out

You might also like

- [cljr-helm](https://github.com/philjackson/cljr-helm) Helm wrapper for cljr.
- Max Penet maintains
   [clojure-snippets](https://github.com/mpenet/clojure-snippets).
- Magnar Sveen made some [datomic-snippets](https://github.com/magnars/datomic-snippets).
- [Discover CLJ Refactor](https://github.com/maio/discover-clj-refactor.el)
