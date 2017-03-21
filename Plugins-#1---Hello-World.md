This is a short tutorial that will walk you through creating a Slacksoc plugin - the fundamental unit of customization for your new Slack bot. We assume here that you have Go and slacksoc installed, and a Slack API token created. Without further ado, here is a "hello world" plugin for Slacksoc:

```go
package main

import "github.com/brenns10/slacksoc/lib"
import "github.com/nlopes/slack"

type hello struct{}

func (h *hello) Describe() string {
	return "a hello world plugin"
}

func (h *hello) Help() string {
	return "This plugin responds to any message containing 'hello' with the" +
		"word 'world'."
}

func (h *hello) HelloWorld(bot *lib.Bot, evt *slack.MessageEvent) error {
	bot.Reply(evt, "world")
	return nil
}

func newHello(bot *lib.Bot, _ string, _ lib.PluginConfig) lib.Plugin {
	h := &hello{}
	bot.OnMatch("hello", h.HelloWorld)
	return h
}

func main() {
	lib.Register("Hello", newHello)
	lib.Run()
}
```

This code can be named `main.go` and run all on its own with `go run main.go config.yaml` (you will need the following yaml configuration):

```yaml
token: PUT IT HERE
plugins:
- name: Hello
```

### The plugin struct

The first thing you may notice (after the imports) is the following line:

```go
type hello struct{}
```

Every plugin needs to have a struct that implements an interface. In our case, a hello world plugin doesn't need to have any variables, so the struct is empty. However, it does have two functions associated with it: `Describe()` and `Help()`. These both are very simple, taking no arguments and returning a string. `Describe()` is used when a user asks the bot for help - it summarizes the purpose of the plugin, and should be one line. `Help()` is used when a user asks the bot for help about your particular plugin - it gives more details, and can span many lines.

### The event handler

Next up is the `HelloWorld()` function:

```go
func (h *hello) HelloWorld(bot *lib.Bot, evt *slack.MessageEvent) error {
	bot.Reply(evt, "world")
	return nil
}
```

This function is of type `MessageHandler`. The type is called that because this function is an "event handler" - it is called when a matching event arrives at the bot. In particular, this one will be called when a message comes in that contains the word "hello". The handler takes as its first argument an instance of the bot, and as its second argument, a pointer to an object giving lots of information about the message that just came in. It returns nil, or an error if it occurs.

The body of the function simply uses a helper function provided by Slacksoc to reply to the message. This helper sends the message to the same "channel" that the original event came in on (whether that is a direct message, public channel, or group). It does not @mention the author.

### The plugin constructor

```go
func newHello(bot *lib.Bot, _ string, _ lib.PluginConfig) lib.Plugin {
	h := &hello{}
	bot.OnMatch("hello", h.HelloWorld)
	return h
}
```

The penultimate function here is a constructor for the plugin. The constructor receives three arguments - an instance of the bot, the name of the plugin, and an object which may contain configuration information. For now, we only care about the first one. The constructor must return an instance of `lib.Plugin`, which our `type hello` implements.

The constructor has to do two things. First, it must create an instance of the plugin struct. Then, it must register the event handler with the bot. Here it uses the `OnMatch()` function. This instructs the bot to call our handler whenever any message matches the regexp `hello`. There are several other functions you can use to register event handlers, which will be discussed later in the wiki.

### Putting it together

In order to use this plugin, the `slacksoc/lib` code must be told that it exists. We use the [`lib.Register`](https://godoc.org/github.com/brenns10/slacksoc/lib#Register) function to add the plugin to an internal list of available plugins. At this time, we give the plugin a name (`Hello`):

```go
lib.Register("Hello", newHello)
```

The registration function simply takes the constructor, since it will get the plugin instance itself by calling the constructor.

Finally, we run the bot!

```go
lib.Run()
```

This should connect to Slack. Go to your team, invite the bot into a channel, and send a message with the world "hello".