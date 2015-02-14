# Using the Figwheel REPL within NRepl

Note: this is initial support, someone needs to take these pieces and create nrepl middleware.

To enable an NRepl connection to the running Fighweel system:

Add an `:nrepl-port` to the `:figwheel` config in your `project.clj`
```
:figwheel {
 :nrepl-port 7888
}
```

Adding the `:nrepl-port` to the config will cause figwheel to start an 
NRepl server into the running Figwheel process. This NRepl server has Cider 
and Piggieback middleware included.

