# Requirements

- https://github.com/tpope/vim-fireplace
- Figwheel >= 0.5.8

# Use

Start the Figwheel process and run following command to connect Fireplace to Figwheel REPL (instead of the default Rhino repl):

```vim
:Piggieback (figwheel-sidecar.repl-api/repl-env)
```