Interesting plugins frequently have state. The bot probably won't be running forever, so it's important to save your state every now and then, and load it on startup. If every plugin implemented its own way to do this, it would be a bit silly. So slacksoc has a state saving mechanism that any plugin can use.

## Defining State

Your state can be any data structure. You can only have one state object, but that can be as complicated as you want. It can contain structs, lists, maps, pointers, etc. The only things it can't contain are functions and channels (which obviously cannot be serialized). The only things that will be exported and imported are the public fields of your struct (the ones that start with capital letters). This is similar to configuration structs!

Since your plugin already has a struct associated with it, you may be able to just use that as your state. However, a more likely situation is that you'll have both configuration and state, and so you'll want to have a struct for each. A general plugin with both state and struct might look like this:

```go
type myPluginState struct {
    // stuff
}

type myPluginConfig struct {
    // stuff
}

type myPlugin struct {
    Name   string // your plugin's name
    Config myPluginConfig
    State  myPluginState
    // not sure what else there is but configuration and state
}
```

When your plugin is constructed, the second argument to the constructor is its name. You should save that somewhere, so you can use it to load and store your state.

In your constructor, call [`GetState`](https://godoc.org/github.com/brenns10/slacksoc/lib#Bot.GetState) to load your state on startup:

```go
bot.GetState(plugin.Name, &plugin.State)
```

If you had old state, it has been loaded into the `State` struct. Otherwise, nothing happened.

## Saving State

When your state changes, you need to let the bot know. The way to do this is to call [`UpdateState`](https://godoc.org/github.com/brenns10/slacksoc/lib#Bot.UpdateState):

```go
bot.UpdateState(plugin.Name, &plugin.State)
```

This will not immediately save the state. Instead, it will just notify the bot of your new state. Depending on how the bot is configured, it might be saved very soon. However, the bot may be configured to only save every so often, to avoid constantly writing to the disk. But in short order, your data will be available.

## Configuring Saves

In your `config.yaml`, you can set two different fields to control this:

```yaml
statefile: "state.gob"
savedelay: 10
```

The `statefile` variable is the filename used for your state file. It should probably have the `.gob` suffix, because it uses Go's gob format. `savedelay` is the minimum time in between saves, in seconds.