As mentioned in the API discussion, you want to avoid blocking the main thread whenever possible. You want your plugin to run quickly and return control back to the bot so that it can handle more events. Thus, you may need to start goroutines (lightweight Go threads) to do work in the background.

Likewise, you may want to make a plugin that does more than wait for messages - maybe it will send reminders after a certain amount of time, or maybe it will keep a connection open with some other service. Whatever the details are, you may need separate threads to deal with that too.

Either way, you will end up starting a goroutine like this:

```go
go // insert some statement to run in another thread

// runs this function in a new thread
go func() {
	// foo
}()
```

### Implications

Concurrency is a big and sometimes difficult subject to understand. This wiki is certainly not the place to learn all about it. However, the main issue we deal with in this project is:

- Many "goroutines" may be running at once. They like to read and write data, and sometimes they like to read and write data that other goroutines may be interested in.
- If two goroutines access the same data at the same time, they could end up reading or writing corrupted data.

This is the problem. Now let's divert our attention to how you should handle concurrency in Slacksoc, before we go back to general concurrency advice.

### Slacksoc's thread safety

When you run goroutines to do things in Slacksoc, here's what you need to know:

- Methods of the bot that lookup users and channels are thread-safe. You can call them from any goroutine safely.
- The `Reply` method of the bot simply places your message into a "chan", and this is thread-safe. You can call this from any goroutine safely.
- Methods of the `API` object are safe, since they make independent HTTP requests. You can call these from any goroutine safely.
- Methods of the `RTM` object are safe (due to their use of chan). But you shouldn't need these anyway.

Even more importantly:
- The `OnEvent()` family of methods **are not thread safe**. You should only be registering event handlers in plugin constructors.
- Data in your plugin struct that is read/modified by a handler and a different goroutine **needs to be protected**. Read on for more info about this.

### General Concurrency

The main way to avoid concurrency problems is by mutual exclusion - that is, making sure that multiple goroutines can't access the same data at the same time. One tool to get mutual exclusion is a "lock", which is something code can "acquire" and then "release" (aka "lock" and "unlock"). Think of it like a lock on a door. One goroutine can unlock the door, step inside, and relock it, so that no other goroutine can enter until it leaves (this is the "lock" / "acquire" operation). When the goroutine is done with its work, it can leave the room ("release" / "unlock"). This "room" is called a "critical section". This lock pattern ends up looking like this in code:

```go
mutex.Lock() // enter the "locked room"
// do a thing. only one thread will ever be here at a time.
// you have MUTUAL EXCLUSION
mutex.Unlock()  // leave the "locked room"
```

Unfortunately, the name "critical section" and the way this code looks gives you the wrong idea. They imply that the *section of code* is what is to be protected by the lock. But actually, what you need to be protecting is *data, not code.* Corruption happens when multiple threads of execution access the same *data* at the same time, not the same *code*.

So, when dealing with concurrency issues, make sure that you think about what data is shared between threads. If data is shared, it should be protected. When you read it and write it, make sure to acquire that data's lock. You can use standard go [`sync` library](https://golang.org/pkg/sync/) for this.

### Example

Here is an example (certainly not complete) of a plugin which keeps a score for amount of Slack activity. Events by a user increase their score, and time decreases everyone's score.

```go
type score struct {
	scores     map[string]int
	scoresLock sync.Mutex
}
```

A handler might increase score like this:

```go
s.scoresLock.Lock()
s.scores[userID] += 5
s.scoresLock.Unlock()
```

A separate thread might do this every minute or so:

```go
s.scoresLock.Lock()
for uid, score := range s.scores {
	s.scores[uid] = score - 1
}
s.scoresLock.Unlock()
```

You might think that it would be safe to simply put the locking and unlocking within the loop body. However, the loop itself is reading from the scores data structure. If the scores are updated during these reads, the loop could read inconsistent data. So, the locking should be around the whole loop.

This stuff is tricky, so be careful!