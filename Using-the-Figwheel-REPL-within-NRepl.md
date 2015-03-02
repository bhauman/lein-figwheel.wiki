# Using the Figwheel REPL within Nrepl

*** Right now this only works for ClojureScript 2843 and 2850 ***

Note: this is initial support, someone needs to take these pieces and create nrepl middleware.

### Config
To enable an nREPL connection to the running Figwheel system:

Add an `:nrepl-port` to the `:figwheel` config in your `project.clj`
```
:figwheel {
 :nrepl-port 7888
}
```

Adding the `:nrepl-port` to the config will cause figwheel to start an 
nREPL server into the running Figwheel process. This nREPL server has Cider 
and Piggieback middleware included.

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

* don't set `cider-repl-use-pretty-printing` to `t` it will cause the Figwheel REPL to
  error because ClojureScript doesn't have pprint yet




