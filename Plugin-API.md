This article gives an overall description of the plugin API for slacksoc. If you read through this, you should end up capable of writing a slacksoc plugin of any complexity. So, let's start at the basics.

## What is slacksoc?

Slacksoc has three parts, corresponding to its three directories:

- `lib` - the part that implements the core bot stuff
- `plugins` - the "batteries included" plugins
- `slacksoc` - a binary that runs the bot with the "batteries included" plugins

If you only want to use the plugins defined in the `plugins` directory, usage is as simple as installing the `slacksoc` package, and running the binary.

However, you're reading the "Plugin API" page, which indicates you'd like to use third-party plugins. There's a bit more to understand here.

## Limits of Go

Go is a very neat programming language. Like many modern language, it is very opinionated and it is much better for some tasks than others. It's debatable whether a Slack bot is one of the tasks that Go is great for, but that's an entirely different discussion.

One obvious limitation that Go has is that everything must be statically linked. This means that (unlike interpreted languages and dynamically linked C) you cannot load plugins at runtime - you must know them all at build time. So, if you'd like to use a third-party slacksoc plugin, you'll need to "write" a program that links to it, and then runs the bot. You'll see how to do that in a moment.

## Plugin registration

A slacksoc Plugin is simply an interface that lets the bot give users some documentation about what your plugin does. Since pretty much every feature of the bot should be part of a plugin, this means that users should be able to get help fairly easily.

In order to use your plugin, the `lib` code must be aware that it exists. To this end, at some point you must call the [`lib.Register()`](https://godoc.org/github.com/brenns10/slacksoc/lib#Register) function, providing the library with your plugin's name, and a constructor. This is called registration, and it must be done before the bot is created and run.

It's fairly easy to make a library which is simply a collection of plugins, in which case you ought to have **no** public symbols, except for one function named `Register` which will register all of your plugins with `lib`. This is how the core plugin collection, [`plugins`](https://godoc.org/github.com/brenns10/slacksoc/plugins) does it.

Finally, you must have a main program which simply calls all the registration functions, and then asks the library to run a bot. You can see the code which accomplishes that for slacksoc [here](https://github.com/brenns10/slacksoc/blob/master/slacksoc/main.go). It's very simple.

## Bot startup

Since every bot is unique, you want to be able to configure them. Every slacksoc bot must have a YAML configuration file. At bare minimum, this file should look like this:

```yaml
plugins:
  - name: Plugin1
  - name: Coffee
```

This plugin name is the one you registered above. More commonly, plugins will require some configuration, in which case you will provide it in the `config` object, like so:

```yaml
plugins:
  - name: Plugin1
  - name: Coffee
    config:
      type: espresso
      bean: Sulawesi
      grind: fine
```

The bot will load each plugin that appears in the configuration file, and it will allow the plugin to initialize itself with the config file's data.

## The Constructor

A plugin [constructor](https://godoc.org/github.com/brenns10/slacksoc/lib#PluginConstructor) (right now) looks like this:

```go
type PluginConstructor func(bot *Bot, name string, config PluginConfig) Plugin
```

That is, it takes an instance of a bot, a name (which doesn't really mean anything right now), and a configuration object, and it should return an instance of the Plugin interface. The [PluginConfig](https://godoc.org/github.com/brenns10/slacksoc/lib#PluginConfig) type is simply a `map[string]interface{}`. I recommend that you use [`mapstructure`](https://godoc.org/github.com/mitchellh/mapstructure) to convert this into whatever internal data you need. You will see an example of this in a moment.

Most of the time, what you will do is create a struct which implements the `Plugin` interface, and then create a constructor for it. The constructor will create and configure the plugin, and then register any handlers it needs.