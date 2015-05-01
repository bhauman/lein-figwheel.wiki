This is a quick introduction to figwheel that hopefully will provide you enough information to use figwheel in a productive way.

This **Quick Start** fills the same role as the ClojureScript [Quick Start](https://github.com/clojure/clojurescript/wiki/Quick-Start). Please see that Quick Start for a solid introduction to how to use the ClojureScript compiler.

### Install Leiningen

To use this tutorial you need to have [leiningen](http://leiningen.org/) installed on your machine. Please visit the [leiningen home page](http://leiningen.org/) to learn how to get lein running.

### The minimal setup

Create a directory to work in called `hello_seymore`. Change into that directory and create a ClojureScript source file.

```
mkdir hello_seymore
mkdir -p src/hello_seymore
touch src/hello_seymore/core.cljs
```

Edit `src/hello_seymore/core.cljs` to look like:

```clojure
(ns hello-seymore.core)

(.log js/console "Hey Seymore sup?!")

```

