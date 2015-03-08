re-frame's reference implementation makes choices in the area of event dispatching/routing and handling. 

Just to be clear: the re-frame pattern doesn't make these choices (it can be implemented in a variety of ways), but the reference implementation does. 

Choices like:
  1. dispatch sends a vector  (not a map)
  2. you can only register one handler per event 

## Not For Everyone

But these choices won't suit everyone. In some cases: 
  - I want to dispatch maps, not vectors
  - I'd like certain handlers to see all events. 
  - I'd like to register multiple handlers for the one event.
  - I'd like to register and unregister event handlers

On the surface, it seems impossible for the reference implementation to handle any of this.  

Not so fast. It turns out that the reference implementation is a more flexible base than you might realise initially. You can build on top of it, even to the point of virtually replacing it. 

In fact, I can imagine a future where a few different approaches are implemented as pluggable layers on top of the reference implementation. 

## Dispatching Maps

Imagine a case where you want to dispatch maps not vectors.  

Perhaps you'd like a key in the dispatched map to hold the event-id (not the first element of the vector as happens in the reference implementation). 

So, instead of doing this:
```clj
(dispatch [:something [ 1 2 3 4]])     ;; event is identified by 1st element of vector
```

you'd perhaps like to do this:
```clj
(dispatch {:event-id :something :values [ 1 2 3 4]}) ;; dispatch a map, with key :event-id
```

There are a few ways to make this happen using what re-frame supplies out of the box. 

First, write an alternative dispatch like this:
```clj
(defn my-dispatch
   [m]
   (dispatch [(:event-id m) m]))    ;; uses re-frame's dispatch
```

Then use it:
```
(my-dispatch  {:event-id  :something :values [ 1 2 3 4]})  ;; dispatch a map!
```

Wait on, that's clearly cheating you say.  To which I'd shrug in a charming mediterranean way and move on to showing you the implementation of the handler: 
```clj
(register-handler
   :something
   (fn 
      [db [_ m]]
      ... use the map m in here))
```

Works for me. 

## A "See All" Handler

Whenever an event is dispatched I want two handlers to be called:
  1. a special "see everything handler"
  2. the handler which is specific to the event

Turns out we can do that. 

Again, let's use a variation on dispatch:
```clj
(defn my-dispatch
  [event-v]
  (dispatch (cons :must-see event-v)))   ;; prepend an event-id
```

Use it like this
```clj
(my-dispatch  [:something 10 20])
```

which we can see will actually end up as:
```
(dispatch [:must-see :something 10 20])  ;; :must-see is on the front
```

And then:
```
(register-handler 
   :must-see         ;; I must see every event  !!!
   (fn [db v]
      ;; dispatch to the 2nd handler, by getting rid of the leading :must-see
      ;; is async ... next handler called after this handler returns
      (dispatch (vec (rest v)))    ;; using rest - get rid of :must-see

      ;; now do somestuff
      db)     ;; always return the new state of the database
```

I know, I know. Outrageous, right?  Want to play some cards?  For money?

BTW, you might also be able to do this by putting a piece of middleware on every handler, and having it do the necessary processing before the real handler gets to work.  Middleware is flexible stuff.


## Pattern Matching Handlers

I'd like to register handlers for a "pattern", not an event-id:

```
(register-handler
    [:star :something]   ;; :star in the sense of a regex STAR
    (fn  [db v]
       .... ))
```

If there was a dispatch like this:
```
(dispatch [[:blah :something] 10 20])   ;; event id is [:blah :something]
```

we would want our handler above to be called because it said it matched  [:star :something] 




## I want To Unsubscribe Handlers

Ohh.  Now I've met my match.  Unsubscribe.  Can't figure out a way to do that.  






