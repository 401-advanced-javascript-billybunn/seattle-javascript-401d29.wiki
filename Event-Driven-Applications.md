## Events in Node
Node applications use a built-in class called an **`EventEmitter`**. You import this class by requiring the `'events'` module in your app. 

Using this class, we can create (or **emit**) an event into the current event pool. 

Any other app requiring the same event pool will have the ability to hear or **listen** to this event with the `.on` method attached to the `EventEmitter`.

Just like we can listen with `.on`, we can stop listening with the `.removeListener` method at any point. 

## Resources
### Read
* [Node Event Emitters Explained][1]
* [Event Driven Programming][2]
### Bookmark
* [Node Event Emitter][3]
* [Node docs: events][4]

[1]: https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a
[2]: https://alligator.io/nodejs/event-driven-programming/
[3]: https://www.tutorialspoint.com/nodejs/nodejs_event_emitter.htm
[4]: https://nodejs.org/api/events.html