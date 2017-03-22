Now that you've seen a basic plugin, a little more information will help you understand how the bot works, and enable you to write much more complex and interesting plugins.

```go
// these are assumed to be imported
import "github.com/brenns10/slacksoc/lib"
import "github.com/nlopes/slack"
```

### EventHandlers

Slack's [RTM API](https://api.slack.com/rtm) is basically a feed of events that stream to our Bot. The bot just uses a "handler" pattern, allowing plugins to register functions that handle different events. The API defines several types of events, such as `message` or `channel_created`. The Go Slack library defines [`RTMEvent`](https://godoc.org/github.com/nlopes/slack#RTMEvent) to hold these events - differentiated by the `Type` field. A plugin can register an `EventHandler` function to handle any RTM Event, so long as the function has this signature:

```go
func ImAnEventHandler(bot *lib.Bot, evt slack.RTMEvent) error {
	// code here!
}
```

You can register this `EventHandler` within your plugin's constructor using the `bot.OnEvent()` function:

```go
bot.OnEvent("message", ...)
```

### Getting more specific event information

An `RTMEvent` is not the most useful struct you could have. The Slack Go library contains definitions for pretty much every RTM event, but they use `CamelCase` instead of `snake_case`, and they end with `Event`. *(protip: use `f` on GoDoc to jump to documentation for a particular symbol)*

If you've registered a handler for a particular type of event, you can simply use a [type assertion](https://tour.golang.org/methods/15) to get the more specific type event out of the `RTMEvent.Data` field. To illustrate this, here is a simple handler for [`MessageEvent`](https://godoc.org/github.com/nlopes/slack#MessageEvent):

```go
func IPrintMessages(bot *lib.Bot, evt slack.RTMEvent) error {
	msgEvent := evt.Data.(*slack.MessageEvent)
	fmt.Println(evt.Msg.Text)
	return nil
}
```

### MessageHandlers

Doing this type assertion would get a bit obnoxious if you had to do it for every plugin. For this reason, we have the `MessageHandler` type. That is, functions with the following signature:

```go
func ImAMessageHandler(bot *lib.Bot, evt *slack.MessageEvent) error {
	// code here!
}
```

You register this with the `OnMessage` handler:

```go
bot.OnMessage("", ...)
```

The empty string there is for the message [subtype](https://api.slack.com/events/message). Normal messages in channels, groups, etc., have no subtype, and thus the empty string. However, some "message-like" events are subtypes: `channel_join`, `channel_leave`, etc.

### Other registration functions

Sometimes you don't want to have your function called for every single message. You could write code to match just the messages you're interested in, but why do that when Slacksoc does it for you?

One situation you may be interested is if someone wrote a message "addressed" to the bot. Like, `@slacksoc: hi there`, or a direct message to your bot. The [`bot.OnAddressed()`](https://godoc.org/github.com/brenns10/slacksoc/lib#Bot.OnAddressed) registration function will only trigger your `MessageHandler` in a case like that. As a bonus, this handler will actually modify the text of the `MessageEvent` to include only the content after the `@slacksoc: ` part.

Another situation you may care about is when a message matches a regular expression. There is a whole family of registration functions for these:

- [`bot.OnMatch(regex string, mh *lib.MessageHandler)`](https://godoc.org/github.com/brenns10/slacksoc/lib#Bot.OnMatch) -
 calls your handler when any regular message matches a regular string (not just those addressed to the bot). This is what we used in the hello world tutorial.
- [`bot.OnMatchExpr(expr *regexp.Regexp, mh *lib.MessageHandler)`](https://godoc.org/github.com/brenns10/slacksoc/lib#Bot.OnMatchExpr) - like `OnMatch` but with a compiled regexp
- [`bot.OnAddressedMatch(regex string, mh *lib.MessageHandler)`](https://godoc.org/github.com/brenns10/slacksoc/lib#Bot.OnAddressedMatch) - calls your handler when a message addressed to the bot matches the regex. Note that this is only run on the portion of the message *after* the `@slacksoc: ` part.
- [`bot.OnAddressedMatchExpr(expr *regexp.Regexp, mh *lib.MessageHandler)`](https://godoc.org/github.com/brenns10/slacksoc/lib#Bot.OnAddressedMatchExpr) - like `OnAddressedMatch` but with a compiled regexp

### CommandHandlers

Finally, the last type of event handler. Many plugins would like to implement some sort of command. Sometimes these commands can be made very conversational with a nice regexp (e.g. `slacksoc, remind me in an hour and two minutes to get the laundry`). However, sometimes you really just want to take arguments like you would with a CLI.

Enter the `CommandHandler` and `bot.OnCommand`!

These take care of the dirty work for you. They give you command line argument parsing that works nearly the same as a standard Unix shell (minus the redirection, piping, functions, etc). You can write a command handler like this:

```go
func Echo(bot *lib.Bot, evt *slack.MessageEvent, args []string) error {
	if len(args) <= 2 {
		bot.Reply(evt, l.Help())
		return nil
	}
	// args[0] is the command name (e.g. "echo")
	// But you don't need to check it because OnCommand does it for you
	bot.Reply(evt, fmt.Sprintf("your argument was:%s", args[1]))
	return nil
}
```

As you can see, a `CommandHandler` is simply a `MessageHandler`, but it takes an additional parameter: the slice of parsed arguments. You could register this as follows:

```go
bot.OnCommand("echo", Echo)
```

Then, the following messages illustrate the Echo command's behavior:

```
In: @slacksoc: echo hello world
Out: your argument was:hello

In: @slacksoc: echo "hello world"
Out: your argument was:hello world

In: @slacksoc: echo 'hello "world"'
Out: your argument was:hello "world"

In: @slacksoc: echo
Out: <help text>

In: echo
Out: <not triggered>
```

**Note:** When using the `args` slice, make sure to check its length and handle that properly - otherwise you could cause an index out of bounds panic that crashes the whole bot!

**Second Note:** If the user fails to enter a message which can be parsed (maybe it has unbalanced quotes), your event handler will not be called. This may be addressed in the future.