re-frame's reference implementation makes choices in the area of dispatching/routing and handling. 

The re-frame pattern doesn't make these choices (it can be implemented in a variety of ways), but the reference implementation does. 

Choices like:
1. dispatch sends a vector  (not a map)
2. register only one handler per event 

But that doesn't suit everyone. In some cases: 
  - I want to dispatch maps, not vectors
  - I'd like certain handlers to see all events. 
  - I'd like to register multiple handlers for the one event
  - I'd like to register and unregister event handlers

Seems impossible for the reference implementation to handle any of this.  

Not so fast. 

It turns out that the reference implementation is a more flexible base than most people realise initially. You can build on top of it, even to the point of virtually replacing it. 

## Dispatching Maps

Imagine a case where you want to dispatch maps not vectors.  Perhaps you'd like a key in the map to hold the event-id

So, instead of doing this:
```
(dispatch [:something [ 1 2 3 4]])
```

you'd perhaps like to do this:
```
(dispatch   {:event-id  :something :values [ 1 2 3 4]})
```

There are a few ways to make this happen using what re-frame supplies. 

First, write our own dispatch like this:

```
(defn dispatch2
   [m]
   [(:event-id m) m])
```

Then use it:
```
(dispatch2   {:event-id  :something :values [ 1 2 3 4]})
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
 






