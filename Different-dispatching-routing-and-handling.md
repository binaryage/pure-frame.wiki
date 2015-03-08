re-frame's reference implementation makes choices in the area of event dispatching/routing and handling. 

The re-frame pattern doesn't make these choices (it can be implemented in a variety of ways), but the reference implementation does. Choices like:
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

In fact, I can imagine a future time in which different approaches are implemented as pluggable layers on top of the reference implementation. 

## Dispatching Maps

Imagine a case where you want to dispatch maps not vectors.  

Perhaps you'd like a key in the dispatched map to hold the event-id (not the first element of the vector as happens in the reference implementation). 

So, instead of doing this:
```clj
(dispatch [:something [ 1 2 3 4]])
```

you'd perhaps like to do this:
```clj
(dispatch   {:event-id :something :values [ 1 2 3 4]})    ;; dispatch a map
```

There are a few ways to make this happen using what re-frame supplies. 

First, write our own dispatch like this:

```clj
(defn dispatch2
   [m]
   (dispatch [(:event-id m) m]))
```

Then use it:
```
(dispatch2   {:event-id  :something :values [ 1 2 3 4]})
```

Wait on, that's clearly cheating you say.  To which, I'd shrug in a mediterranean way and move on to showing you the implementation of the handler: 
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

Again, lets use our own variation on dispatch:
```
(defn dispatch3
  [event-v]
  (dispatch (cons :must-see event-v)))   ;; add a new event-id to the front
```

Use it like this
```
(dispatch3 [:something 10 20])
```

which we can see will actually end up as 
```
(dispatch [:must-see :something 10 20])    ;; :must-see is now on the front
```

And then:
```
(register-handler 
   :must-see         ;; i must see every event
   (fn [db v]
      ;; dispatch to the real handler, by getting rid of the leading :must-see
      ;; this is async ... handler will be called after this handler returns
      (dispatch (vec (rest v)))   ;; 
      .... do important stuff
      db)     ;; always return the new state of the database
```


**or**

```
(defn dispatch2
   [m]
   [:my-router  m])   ;; all your events will end up going to the one handler
```

And then 
```
(register-handler 
   :my-router 
   (fn [db [_ m]]
      (dispatch  [(:event-id m) m])
```
 






