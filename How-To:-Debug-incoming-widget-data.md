If you want to log incoming data to the console, you can use the following setting in `application.coffee`

```coffeescript
Dashing.on 'ready', ->
  Dashing.debugMode = true
```

Otherwise, drop a `debugger` line in the `onData` method of a widget.

```coffeescript
onData: (data) ->
    debugger
```