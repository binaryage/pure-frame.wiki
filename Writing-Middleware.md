### Ignore This page

[This Page is Under Construction - Ignore]


### On Middleware

<blockquote class="twitter-tweet" lang="en"><p>Sometimes I feel like I’m just pretending to have imposter syndrome.</p>&mdash; Peter Seibel (@peterseibel) <a href="https://twitter.com/peterseibel/status/570974451409383424">February 26, 2015</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>


[This Page is Under Construction - Ignore]


## Handler Imposters

Middleware is a function. 

They take one parameter, a handler. And they return a handler.  An imposter handler which "wraps" the original one. 

## Normal Form

Here's the template for writing a middleware:

```Clojure
(defn my-middleware
  [handler]
  (fn new-handler
     [db v]
     ... something in here)))
```

An event handler is:
 - a function which takes two parameters:  current state, event
 - and which returns a value

```Clojure
(defn my-handler
   [db event]
   ... do something )
```

Middleware is:
  - a function which takes two parameters:   current state, event
  - and which returns a value

See the similarity.  



[Under Construction]
