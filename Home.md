Welcome to the slacksoc wiki! Currently this is the best starting place for information on how to create Slacksoc plugins.

### Prerequisites

Slacksoc is implemented in [Go](https://golang.org/), an open-source programming language created at Google. You'll need to learn at least a bit of it to do plugin work. A good place to start is the [tour](https://tour.golang.org/welcome/1).
- You'll want to [install](https://golang.org/doc/install#install) it on your computer...
- Then you can get the source and all required libraries with `go get github.com/brenns10/slacksoc/slacksoc`

Slacksoc uses the [Slack RTM API](https://api.slack.com/rtm) to listen and respond to events. You'll have to get a bit familiar with it in order to work on plugins. In addition, Slacksoc uses [this Go library](https://godoc.org/github.com/nlopes/slack) for the API. You'll want to refer to the documentation of both simultaneously.

For testing, you'll need an API key. An easy solution is to create your own Slack team for testing and use the one custom API key from there. Try to be polite to Slack and conserve the number of teams (share with others if you can!).

### Plugin Development

Refer to the following wiki pages in order to learn what you need to know about making plugins.

- [Hello World](Plugins-%231---Hello-World)
- [Event Handlers](Plugins-%232-Event-Handlers)
- [Slack API](Plugins-%233-Slack-API)
- [Configuration](Plugins-%234-Configuration)
- [Concurrency](Plugins-%235-Concurrency)
- [State](Plugins-%236-State)

### Resources

- [Bot API Reference](https://godoc.org/github.com/brenns10/slacksoc/lib)
- [Core Plugins](https://github.com/brenns10/slacksoc/tree/master/plugins) - reading the code for core plugins can help you learn
- [Go Slack API Reference](https://godoc.org/github.com/nlopes/slack)
- [Slack API Reference](https://api.slack.com/)
- [mapstructure Reference](https://godoc.org/github.com/mitchellh/mapstructure)