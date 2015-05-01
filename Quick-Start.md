**This under edit and is being targeted to the next release of figwheel 0.3.0**

This is a quick introduction to figwheel that hopefully will provide you enough information to use figwheel in a productive way.

This **Quick Start** fills the same role as the ClojureScript [Quick Start](https://github.com/clojure/clojurescript/wiki/Quick-Start). Please see that Quick Start for a solid introduction to how to use the ClojureScript compiler.

### Install Leiningen

To use this tutorial you need to have [leiningen](http://leiningen.org/) installed on your machine. Please visit the [leiningen home page](http://leiningen.org/) to learn how to get lein running.

### The minimal setup

Create a directory to work in called `hello_seymore`. Change into that directory and create a ClojureScript source file, a project file and an index.html.

```
mkdir hello_seymore
cd hello_seymore
touch project.clj
touch index.html
mkdir -p src/hello_seymore
touch src/hello_seymore/core.cljs
```

Edit `src/hello_seymore/core.cljs` to look like:

```clojure
(ns hello-seymore.core)

(.log js/console "Hey Seymore sup?!")

```

Now you will need edit the `project.clj` as follows:

```clojure
(defproject hello-seymore "0.1.0-SNAPSHOT"
  :dependencies [[org.clojure/clojure "1.6.0"]
                 [org.clojure/clojurescript "0.0-3195"]]
  :plugins [[lein-cljsbuild "1.0.5"]
            [lein-figwheel "0.2.9"]]
  :cljsbuild {
    :builds [{:id "dev"
              :source-paths ["src"]
              :figwheel true
              :compiler {:main hello-seymore.core
                         :optimizations :none} 
             }]
   }
}
```

At this point make sure you are in the project root directory `hello_seymore` and run figwheel as follows:

```
lein figwheel
```

You should see a bunch of clojure libraries get downloaded and installed into your local maven repository (which happens to be in `~/.m2` on my Mac).

After that figwheel will start up, compile your `hello_seymore.core` library and try to start a repl, BUT THE REPL WILL NOT START, sorry for the caps but this behavior is expected.

If you list your project directory you should see this:
```
$ ls

```


