# Where does the name come from?
The name snap is a bit of a triple entendre. 
- It is a simple _protocol_ that can be used for network announcements. Actually, protocol is an overstatement. It's really just a convention for interpreting a byte array as a message. Some mechanisms of getting the array from place to place are provided, but the message is transport independent.
- The intent is for things to be easy. "It's a snap".
- There is a long history of people accomplishing tasks with a simple [button press](https://www.youtube.com/watch?v=Aq3rhVK7ctA&t=9s)
or even a [snap of their fingers](https://www.youtube.com/watch?v=kaTvXInSzQQ&t=16s),
The latter has largely been limited to magicians, conjurors, witch-wigglers, wangateurs, and fortune tellers.
I want to add computer scientists to that list.

# Why wouldn't I use an automation platform like [Home Assistant](https://www.home-assistant.io/) instead?
Maybe that would be better. Either way, interoperating with such things is a future goal.

# Why do you need to track state for announcements?
- You **don't need to store state** to make announcements in response to announcement requests.
- You **need to store state** if you want to make announcements in response to a state change.

# Why don't you use MQTT?
MQTT needs a broker and UDP doesn't. As [MQTT/UDP](https://mqtt-udp.readthedocs.io/en/latest/#) puts it "Your network does most of the broker’s work."
Interoperating with both MQTT and MQTT/UDP might be useful in the future.

# Why don't you store state in a database?

# What languages do you support?
Right now, just Java. Go, Python, Dart, Rust, Ruby, Swift, JavaScript, TypeScript, Erlang, and Clojure are all on my personal radar.
That long language list just represents things I would like to develop enough so that use of snap doesn't equate to needing to write a port.

# What network protocols do you support?
Right now, just UDP. TCP, IP, HTTP, WebSockets, [Stomp](https://stomp.github.io/), MQTT, JMS, SQS, AMQP, and ActivityPub are all on my personal radar.

# What wireless protocols do you support?
Right now, just WiFi (via IP on the host machine). Bluetooth, Zigbee, ZWave, and Lora are all on my personal radar.  

# Why don't you support this other language/protocol/thing?
I might. Make a case for it. 
The goal is to support as many things as possible so that the ability to get a message from place to place is easy.

# How do I write a button/sensor?

# How do I write a display/command?

# Isn't this all insecure?
**Absofrickinlutelly**. 
However, I've thought about ways to make it secure in the unlikely event that it is used by other people.
I have a long history of abandoned personal projects. 
If enough other people start to use this that security is a real concern, I will happily shift my focus.

# Why don't you use the cloud?
- A connection to the Internet is slower and less reliable than a connection between two machines on a network.
- That needs keys and accounts and stuff.

# Why tags?

# What kind of user activity are you trying to facilitate?

# What were you thinking?
- OSGI
- [The Whiteboard Pattern](http://docs.osgi.org/whitepaper/whiteboard-pattern/020-background.html)
- Software ICs
- Network Attached Stream Deck
- Enterprise Message Patterns
- Event bus
- Redis
- Redux
- Tuple Spaces
- Fallacies of distributed computing
- What is the computer that is the network?