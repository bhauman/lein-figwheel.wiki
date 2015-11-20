# Using the Figwheel REPL within nREPL

> Currently being edited

This requires `figwheel 0.5.0` or later.

### First the classpath

If you don't use `lein cljsbuild` or `lein figwheel` to start your compile 
process it is quite likely that your classpath is missing your ClojureScript 
source paths.

A typical `project.clj`:

```
(defproject repler "0.1.0-SNAPSHOT"
  :description "FIXME: write this!"
  :url "http://example.com/FIXME"
  :license {:name "Eclipse Public License"
            :url "http://www.eclipse.org/legal/epl-v10.html"}

  :dependencies [[org.clojure/clojure "1.7.0"]
                 [org.clojure/clojurescript "1.7.170"]]

  :plugins [[lein-figwheel "0.5.0-1"]]

  :source-paths ["src"] ;; <--- Note classpath

  :clean-targets ^{:protect false} ["resources/public/js" :target]

  :cljsbuild {:builds
              [{:id "dev"
                :source-paths ["cljs_src"] <--- note this isn't in source-paths above
                :figwheel true
                :compiler {:main repler.core
                           :asset-path "js/out"
                           :output-to "resources/public/js/repler.js"
                           :output-dir "resources/public/js/out" }}]})
```

When you run `lein figwheel` the `cljs_src` directory is added to `:source-paths` 
(and eventually added to the classpath) in your environment for you. This is needed 
if you have any `.clj` or `.cljc` files in your `cljs` source directories. 

We can fix this by either setting the root level `:source-paths` like this:

```
(defproject repler "0.1.0-SNAPSHOT"
  ...
  :source-paths ["src" "cljs_src"] ;; <--- Note classpath
  ...
 )
```

or use lein profile merging to alter the `:source-paths`. 

```
(defproject repler "0.1.0-SNAPSHOT"
  ...
  :source-paths ["src"] 
  :profiles {:dev {:source-paths ["cljs_src"]}}
  ...
 )
```

This is dependent on your deployment goals and how you are sharing code 
within your project.

### Add `figwheel-sidecar` as a dependency

I'm going to add `figwheel-sidecar` as a development time dependency:

```
(defproject repler "0.1.0-SNAPSHOT"
  ...
  :source-paths ["src"] 
  :profiles 
    {:dev {:dependencies [[figwheel-sidecar "0.5.0-1"]]
           :source-paths ["cljs_src"] }}
  ...
 )
```

### Launching figwheel from nREPL

At this point let's test and see that you can launch figwheel from nREPL:

In the root of your project directory (where your project.clj is) start nREPL:

```
lein repl
```

This should launch a Clojure nREPL session.
Now at the prompt type this:

```
user> (use 'figwheel-sidecar.repl-api)
nil
user> (start-figwheel!)
Figwheel: Starting server at http://localhost:3449
Figwheel: Watching build - dev
Compiling "resources/public/js/repler.js" from ["src"]...
Successfully compiled "resources/public/js/repler.js" in 2.06 seconds.
#<SystemMap>
user> 
```

You have successfully started figwheel within an nREPL session!

An important note about configuration.  The `(start-figwheel!)` will automatically 
pull your configuration from the `project.clj` BUT ... **no leiningen profile merging will occur** 
(this is because we are reading it raw from the `project.clj` file).

You can pass the configuration straight into the `figwheel-sidecar.repl-api/start-figwheel!` function if you prefer:

```
user> (def figwheel-config
        {:figwheel-options {} ;; <-- figwheel server config goes here 
         :build-ids ["dev"]   ;; <-- a vector of build ids to start autobuilding
         :all-builds          ;; <-- supply your build configs here
           [{:id "dev"
             :figwheel true
             :source-paths ["cljs-src"]
             :compiler {:main "repler.core"
                        :asset-path "js/out"
                        :output-to "resources/public/js/repler.js"
                        :output-dir "resources/public/js/out" }}]})
user> (start-figwheel! figwheel-config)
Figwheel: Starting server at http://localhost:3449
Figwheel: Watching build - dev
Compiling "resources/public/js/repler.js" from ["src"]...
Successfully compiled "resources/public/js/repler.js" in 2.06 seconds.
#<SystemMap>
```

Now that we can configure and launch the figwheel autobuilding process from nREPL let's 
look at launching the Figwheel REPL.

### Launching the figwheel CLJS REPL

We are not ready to launch the figwheel CLJS REPL yet. In order for a 
CLJS REPL to work over an nREPL connection we will need to install nREPL 
middleware that intercepts the nREPL input messages and 
evals them in a ClojureScript REPL.

This is what [piggieback](https://github.com/cemerick/piggieback) does.

Let's add piggieback nREPL middleware to our `project.clj`.

```
(defproject repler "0.1.0-SNAPSHOT"
  ...
  :source-paths ["src"] 
  :profiles 
    {:dev {:dependencies [[com.cemerick/piggieback "0.2.1"] <-- Note
                          [figwheel-sidecar "0.5.0-1"]]
           :source-paths ["cljs_src"] }}
  :repl-options {:nrepl-middleware [cemerick.piggieback/wrap-cljs-repl]} <-- Note
  ...
 )
```

So we added the `[com.cemerick/piggieback "0.2.1"]` to our development time dependencies and
we added the piggieback middleware hook to our `:nrepl-middleware`.

Now we have everything we need to use Figwheel from nREPL.


To check that this is working launch nREPL again from lein:

```
lein repl
```

and at the prompt try this:

```
user> (use 'figwheel-sidecare.repl-api)
nil
user> (start-figwheel!)
Figwheel: Starting server at http://localhost:3449
Figwheel: Watching build - dev
Compiling "resources/public/js/repler.js" from ["src"]...
Successfully compiled "resources/public/js/repler.js" in 2.06 seconds.
#<SystemMap>
user> (cljs-repl)
Launching ClojureScript REPL for build: dev
Figwheel Controls:
          (stop-autobuild)                ;; stops Figwheel autobuilder
          (start-autobuild [id ...])      ;; starts autobuilder focused on optional ids
          (switch-to-build id ...)        ;; switches autobuilder to different build
          (reset-autobuild)               ;; stops, cleans, and starts autobuilder
          (reload-config)                 ;; reloads build config and resets autobuild
          (build-once [id ...])           ;; builds source one time
          (clean-builds [id ..])          ;; deletes compiled cljs target files
          (print-config [id ...])         ;; prints out build configurations
          (fig-status)                    ;; displays current state of system
  Switch REPL build focus:
          :cljs/quit                      ;; allows you to switch REPL to another build
    Docs: (doc function-name-here)
    Exit: Control+C or :cljs/quit
 Results: Stored in vars *1, *2, *3, *e holds last exception object
Prompt will show when Figwheel connects to your application
To quit, type: :cljs/quit
cljs.user>
```

Note that you will have to have figwheel setup correctly and will have to
open your application in the browser before the `cljs.user>` prompt will appear.

Hopefully this is all working for you. Please remember that using figwheel withing nREPL is
still considered advanced level stuff.  If you are still new to Figwheel and CLJS development 
this is probably not the place to start.   

Add an `:nrepl-port` to the `:figwheel` config in your `project.clj`
```
:figwheel {
 :nrepl-port 7888
}
```

Adding the `:nrepl-port` to the config will cause figwheel to start an 
nREPL server into the running Figwheel process. As of Figwheel 0.4.0, neither the piggieback or cider middleware are included.

In order to include the piggieback middleware, modify your project.clj as shown in the installation instructions at https://github.com/cemerick/piggieback

Then run `lein figwheel` to start the nrepl server.

### Connect to nREPL

Next connect to the nREPL server with your editor or some other nREPL client:
In Emacs this is: M-x cider-connect

Once you are connected to nREPL server you can start a Figwheel CLJS REPL 
into your running CLJS application.

### Start Figwheel REPL within nREPL
```
user> (use 'figwheel-sidecar.repl-api)
user> (cljs-repl)
```

This will launch the Figwheel REPL and you will see:
```
Launching ClojureScript REPL for build: example
Figwheel Controls:
          (stop-autobuild)           ;; stops Figwheel autobuilder
          (start-autobuild [id ...]) ;; starts autobuilder focused on optional ids
          (switch-to-build id ...)   ;; switches autobuilder to different build
          (reset-autobuild)          ;; stops, cleans, and starts autobuilder
          (build-once [id ...])      ;; builds source once time
          (clean-build [id ..])      ;; deletes compiled cljs target files
          (fig-status)               ;; displays current state of system
          (add-dep [org.om/om "0.8.1"]) ;; add a dependency. very experimental
  Switch REPL build focus:
          :cljs/quit                 ;; allows you to switch REPL to another build
    Docs: (doc function-name-here)
    Exit: Control+C or :cljs/quit
 Results: Stored in vars *1, *2, *3, *e holds last exception object
Prompt will show when figwheel connects to your application
Type `:cljs/quit` to stop the ClojureScript REPL
```
When you do this make sure that you have your app open in a browser (or other host).
You may need to refresh the browser to get your `cljs.user>` REPL prompt to show up.

Alternatively you can add the following function and binding to your emacs:
```elisp
(defun cider-figwheel-repl ()
  (interactive)
  (save-some-buffers)
  (with-current-buffer (cider-current-repl-buffer)
    (goto-char (point-max))
    (insert "(require 'figwheel-sidecar.repl-api)
             (figwheel-sidecar.repl-api/cljs-repl)")
    (cider-repl-return)))

(global-set-key (kbd "C-c C-f") 'cider-figwheel-repl)
```

### Figwheel system api available in nREPL 

It is interesting to note that all the Figwheel system control functions that
are available in the Figwheel REPL are also available in the `figwheel-sidecar.repl-api` 
namespace.

You can see the docs for the api in nREPL like so (you must be back at the nREPL prompt):
```
user> (api-help)
```

The result will be:

```
cljs-repl  ([] [id])
Starts a Figwheel ClojureScript REPL for the provided build id (or the first default id).

fig-status  ([])
Display the current status of the running Figwheel system.

start-autobuild  ([& ids])
Starts a Figwheel autobuild process for the builds associated with the provided ids (or the current default ids).

stop-autobuild  ([])
Stops the currently running autobuild process.

build-once  ([& ids])˘
Compiles the builds with the provided build ids (or the current default ids) once.

clean-builds  ([& ids])
Deletes the compiled artifacts for the builds with the provided build ids (or the current default ids).

switch-to-build  ([& ids])
Stops the currently running autobuilder and starts building the builds with the provided ids.

reset-autobuild  ([])
Stops the currently running autobuilder, cleans the current builds, and starts building the default builds again.

api-help  ([])
Print out help for the Figwheel REPL api

add-dep  ([dep])
Attempts to add a maven dependency from clojars.
```

So all these functions are available within the Clojure nREPL for your convenience.

## Emacs Cider notes

* If you're not running `ClojureScript 0.0-3255+` then don't set `cider-repl-use-pretty-printing` to `t`. This prevents the Figwheel REPL from erroring due to a lack of pprint support in ClojureScript.