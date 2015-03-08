re-frame's reference implementation makes choices in the area of event dispatching/routing and handling. 

Just to be clear: the re-frame pattern doesn't make these choices (it can be implemented in a variety of ways), but the reference implementation does. 

Choices like:
  1. dispatch sends a vector  (not a map)
  2. you can only register one handler per event 
  3. you can't unregister handlers

## Not For Everyone

But these choices won't suit everyone. 

In some cases, you might want: 
  - to dispatch maps, not vectors
  - to have certain handlers see all events. 
  - to register multiple handlers for the one event.
  - to register and unregister event handlers

On the surface, it seems impossible for the reference implementation to handle any of this.  

Not so fast. The reference implementation is a more flexible base than you might realise initially. You can build on top of it and, if it really can't do what you want, you can insert your own routing method. 

In fact, I can imagine a future in which a few different approaches are implemented as pluggable layers on top of the reference implementation. 

Which is not to say you won't just fork and do your own thing.  All good. But, before you do, be aware that there is more flexibility in re-frame's base implementation than you might imagine.

## Dispatching Maps

Imagine the case where you want to dispatch maps, not vectors.  

A key in the dispatched map will hold the event-id (not the first element of the vector as happens in the reference implementation). 

So, instead of doing this:
```clj
;; event is identified by 1st element of vector
(dispatch [:something [ 1 2 3 4]])    
```

you'd perhaps like to do this:
```clj
;; dispatch a map, with key :event-id which identifies the event
(dispatch {:event-id :something :values [ 1 2 3 4]}) 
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

That handler gets easy access to the map `m`. Works for me. 

## A "See All" Handler

Whenever an event is dispatched I want two handlers to be called:
  1. a special "see everything handler"
  2. the handler which is specific to the event

Turns out we can do that. 

Again, let's use a variation on dispatch:
```clj
(defn my-dispatch
  [event-v]
  ;; dispatch but first prepend an event-id
  (dispatch (cons :must-see event-v)))   
```

Use it like this
```clj
(my-dispatch  [:something 10 20])
```

which we can see will actually end up as:
```
(dispatch [:must-see :something 10 20])   ;; :must-see is on the front
```

And then:
```
(register-handler 
   :must-see         ;; This handler sees every event!! 
   (fn [db v]
      ;; dispatch to the 2nd handler, by getting rid of the leading :must-see
      ;; is async ... next handler called after this handler returns
      (dispatch (vec (rest v)))    ;; using rest - get rid of :must-see

      ;; now do somestuff
      db)     ;; always return the new state of the database
```

I know, I know. Outrageous, right?  Want to play some cards?  For money?

BTW, you might also be able to do this by putting a piece of middleware on every handler, and having it do the necessary processing before the real handler gets to work.  Middleware is flexible stuff.


## Some Crazy Hard Requirement

Instead of registering handlers for a specific event-id, I'd like to register handlers for a "pattern".  Think regex pattern.  And if a dispatched event matches any handler's registered pattern, then that handler should be invoked.  And also handlers have a priority. 

Now, it doesn't matter how wild the schema is, just imagine it can't be done in re-frame.  No chance. 

Here's how we plug in a new router. 

1. register a single handler with re-frame. Just one.

1. Create and use a dispatcher which sends all events to that one handler. 

   ```clj
     (defn my-dispatch
      [event-v]
      (dispatch (cons :only-one event-v)))   ;; prepend an event-id
   ```

  The dispatches will look normal.  No hint of the fact they all go to one place.

1. In this single handler for `:only-one` you can now plugin whatever routing you want, based on whatever alternative registration schemes you devise. 

So this is at the other end of the spectrum to the techniques highlighted above.  This is where you are using as little of re-frame as possible.  The dispatch process looks similar, but the routing and registering is done in whatever advanced/complicated way you need.  But you do it by plugging in the routing to a handler. 

