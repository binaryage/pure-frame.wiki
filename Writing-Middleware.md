### Ignore This page

[This Page is Under Construction - Ignore]


### On Middleware

<blockquote class="twitter-tweet" lang="en"><p>Sometimes I feel like I’m just pretending to have imposter syndrome.</p>&mdash; Peter Seibel (@peterseibel) <a href="https://twitter.com/peterseibel/status/570974451409383424">February 26, 2015</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>


[This Page is Under Construction - Ignore]


## Handler Imposters

A Middleware is a function. 

It takes one parameter, a handler. And it will return a handler.  

Think about the handler returned as an imposter for the one given.  Normally, the handler returned warps the one given in some way, altering the behaviour of the one given, or side-effecting in some useful way. 

## Template

Every middleware function fits this template: 

```Clojure
(defn my-middleware
  [handler]
  (fn new-handler
     [db v]
     ... something in here)))
```

### Null Middleware

This is the simplest possible middleware.

```Clojure
(defn does-nothing-middleware
  [handler]
  handler))
```

Here's a slightly more complicated version that still does nothing
```
(defn almost-does-nothing-middleware
  [handler]
  (fn new-handler
    [db v]
    (handler db v)))    ;; do nothing but pass on the call
```

### Horrible Mistake Middleware

Due to someone else's mistake (probably the guys in marketing), this middleware has a bug. It always reinterprets the event. 

```Clojure
(defn mistaken-middleware
   [handler]
   (fn new-handler
     [db v]
     (handler db [:send-spam true])))    ;; does not pass through the right event !!!!
```

So we can see that middleware can do things to `db` and `v` BEFORE they are passed in the the handler. 
Middleware is:
  - a function which takes two parameters:   current state, event
  - and which returns a value

See the similarity.  



[Under Construction]