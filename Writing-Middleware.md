> Sometimes I feel like I’m just pretending to have imposter syndrome.

> -- That which Middleware returns, having existential doubt 

## Handler Imposters

A Middleware is a function. 

It takes one parameter, an event handler. And it will return an event handler.  

But here's the thing:  it won't return a real handler - it will return something that pretends to be a handler. This imposter handler will often modify the behaviour of the original handler, or side-effect in some useful way. 

## Template

Every middleware function fits this template: 

```Clojure
(defn my-middleware
  [handler]                 ;;  <--- middleware takes a handler argument
  ... in here we return a handler)
```
Almost 100% of middleware fit the following more specialised template: 

```Clojure
(defn my-middleware
  [handler]                 ;;  <--- middleware takes a handler argument
  (fn imposter-handler      ;;  <--- returns what looks like a handler to me
     [db v]                 ;;  <--- yep takes the right parameters
     ... something in here)))  ;; <--- what happens in here ??
```

### Null Middleware

This is the simplest possible middleware. But it isn't much of an imposter. It actually returns the original handler untouched. Duh!  It was thrown out of middleware school.

```Clojure
(defn does-nothing-middleware
  [handler]
  handler))   ;; give back the same handler
```

Here's a slightly more complicated version of the do nothing middleware
```
(defn almost-does-nothing-middleware
  [handler]
  (fn imposter-handler
    [db v]
    (handler db v)))    ;; when called, this handler just calls the original handler
```

### Horrible Mistake Middleware

Due to someone else's mistake (probably the guys in marketing), the following middleware has a bug. It always forwards the wrong event. 

```Clojure
(defn buggy-middleware
   [handler]
   (fn imposter-handler
     [db v]
     (handler db [:send-spam true])))    ;; yikkes. Does not pass through 'v' 
```

### Trim V Middleware

Events (`v`) always have the form:  `[:some-id some other parameters]`.  Good if we could trim off that annoying first element `:some-id`.  How about this ...

```Clojure
(defn trim-v
   [handler]
   (fn imposter-handler
     [db v]
     (handler db (rest v))))    ;; get rid of the pesky first element of v
```

Simple, but slightly risky.  `v` comes in as a `vector`, but is passed on as a `list`. Perhaps we should put a `vec` around the `rest`. 


### A Pure Handler

By default, re-frame assumes that handlers expect an atom as the first parameter.

```Clojure
(defn trim-v
   [handler]
   (fn imposter-handler
     [db v]
     (handler db (rest v))))    ;; get rid of the pesky first element of v
```

So we can see that middleware can do things to `db` and `v` BEFORE they are passed in the the handler. 
Middleware is:
  - a function which takes two parameters:   current state, event
  - and which returns a value

See the similarity.  



[Under Construction]