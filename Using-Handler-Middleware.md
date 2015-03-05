> This page has nothing to do with [ring middleware](https://github.com/ring-clojure). It has to do with re-frame's middleware used on the client side to wrap event handlers. It has nothing to do with servers handling requests.

re-frame allows you to wrap `event handlers` in `Middleware`.

In response, we might wonder "What is Middleware?" and "Why do I need it"? 

### Why Middleware?

We want simple event handlers, right?  As simple as possible.  Middleware helps deliver this goal.

Middleware can factor out commonality, hide complexity and introduce further steps into the "Derived Data, Flowing" story promoted by re-frame.

### What's Middleware?

I could tell you this:

> The term Middleware refers to a set of conventions that programmers adhere to so that they can flexibly create domain-specific function pipelines. 

Terse, accurate - and completely useless ... unless you __already__ know what Middleware is.

I think the best way to understand Middleware is to first see it __used__. Only then, look at how it is written. This page deals with usage, and there's another page on writing them.

### Unpacking "Middleware"

The name `Middleware` is misleading. It is the exact opposite of what it should be.

`Middleware` has nothing to do with the middle, and everything to do with the outside. Seriously, it should be called `Outsideware`.  Unfortunately I don't have enough seniority to change the entire software industry (yet!), so we'll stick with this annoying name for the moment. 

Think about it this way:  you have written a `handler`, which is like a piece of ham. And if you use a `Middleware`, it will be like bread either side of your ham, which makes the sandwich.  

And if you have two pieces of Middleware, it is like you put another pair of bread slices around the outside of the existing sandwich to make a sandwich of the sandwich. Now it is a very thick sandwich. Middleware wraps around the outside. 

Here is an `N` point plan to achieve Sandwich enlightenment: 

#### 1. Notice The Built In Middleware

re-frame comes with free middleware: 

 - __pure__:  allows you to write pure handlers. This middleware is so critical that it is automatically applied by `register-handler`. On the other hand, because it is automatically supplied, you can almost ignore it. 
 - __undoable__:  allows you to store away the current value in `app-db`, so you can later undo!
 - __enrich__:  this one gives us more derived data flowing.
 - __debug__: report each event as it is processed. Shows incremental [`clojure.data/diff`](https://clojuredocs.org/clojure.data/diff) reports.
 - __path__:  a convenience. Simplifies our handlers.
 - __trim-v__:  a convenience. More readable handlers.
 - __after__: perform side effects, after a handler has run.  Report if the data in `app-db` matches a schema. 

To use them, first require them:
```Clojure
(ns my.core
  (:require
    [re-frame.core :refer [debug undoable path]])
```

#### 2. Realise Middleware Are Functions

They are functions which turn handlers, into handlers.
```
  (handler) -> handler
```

You give a `handler` as a parameter to `Middleware`, and it will return a `handler` - a new version of the handler you passed in. 

You could supply this returned handler to `register-handler` if you wanted to.  It looks like a handler, it quacks like a handler. Yep, its a regular handler. 

#### 3. See An Example

We'll start with a middleware called `trim` which is useful if you are offended by underscores. 

Say our components need to do this kind of thing:
```
(dispatch [:delete-item 42])  
```

So, we write a handler:
```clj
(defn delete-handler
  [db [_  key-to-delete]]   
  (dissoc db key-to-delete))
```

Event handlers take two parameters:
  - the current state of the database, called `db` above
  - the event vector (given to dispatch) which you can see above is destructured: `[_ key-to-delete]`. It would be something like `[:delete-item 42]` and we want to ignore the first element, and pick up the second. Hence the underscore in the first place.

and they return the new state of the database.

We register this handler: 
```clj
(register-handler :delete-item  delete-handler)
``` 

Done. Working.

Except, remember we don't like underscores. Really don't like them. Just look at it there in the handler above, almost mocking us with its offensive lack of aesthetic beauty.

We want to write our handler like this:
```clj
(defn delete-handler
  [db  [key-to-delete]]      ;; bliss, not an underscore in sight
  (dissoc db key-to-delete))
```

But how?  The re-frame router calls handlers with the entire event vector and that means the 1st element is a bit useless, but there's no getting away from its existence. 

Middleware to the rescue. We do this:
```clj
(register-handler :delete-item (trim delete-handler))    ;; <== trim used here !!
```

`trim` is Middleware, right?  Which means:
  - it is a function
  - you pass in a handler, and it returns a handler

```Clojure
(trim delete-handler)      ;; returns a new handler (which wraps delete-handler)
```

`trim` is the bread wrapping around.  `delete-handler` is the ham. 

When the re-frame router calls the registered handler for `:delete-handler` it is calling a handler which `wraps` our handler, and which gets rid of the first annoying element of the event vector, before it gives it our handlers. 

Do you remember back in the day, when you thought OO was cool? So young and foolish. Your head was full of GOF Design Patterns ... like "The Adapter Pattern"?  Well, `trim` is an adapter, but in functional clothing.  Lucky those old days weren't a complete loss, right? 

But not all Middleware returns adaptors.

Before we move on, be aware that there's also this way to register: 
```Clojure
(register-handler          ;; the normal, standard way 
   :delete-item
   trim                    ;; <== middleware here
   delete-handler)         ;; <== real handler here
```

a 3-arity version of `register-handler` which takes the "wrapping" middleware as the 2nd parameter. 


#### 4. Grasp Composition

The nice thing about `Middleware` is that multiple of them can be composed into a multi-step pipeline. So easy too.

Each individual piece of `Middleware` can do one simple job, but multiple of them can be combined in myriad ways.

In fact, shortly, by following a couple of rules, you'll be writing your own `Middleware` and adding it to pipelines. Some Logging Middleware, maybe.

Middleware composes via `comp`
```Clojure
(def undo-pure   (comp pure undoable))   ;; comp is given two middleware
```

`undo-pure` is Middleware.  For the moment, forget that it is a pipeline of two Middleware. See it just as you saw `pure` by itself above.  We can do this:

```Clojure
(register-handler
   :delete-item
   (undo-pure delete-handler-2))    ;; <== used the same way we used "pure"

(register-handler
   :delete-item
   undo-pure             ;;  3-arity allows middleware to be supplied 
   delete-handler-))   
```

What does `undoable` do?  Well, it side effects. Prior to your handler being called, `undoable` will store the current value in `app-db` so that it can later be restored (via an undo). 

`pure` was an adaptor. `undoable` side-effects. Both are middleware. And they compose via `comp`. 

Realise also that we believe in [`data` > `fucntions` > `macros`](https://www.youtube.com/watch?v=3oQTSP4FngY&t=414) so you can supply a vector of middleware to the 3-arity version:

```Clojure
(register-handler
   :delete-item
    [pure undoable  (when blah? debug)]   ;; <== middleware as a vector (debug is middleware)
   delete-handler-2) ;; <== handler here
```

#### 5. Middleware Factories 

Sometimes you need to parameterise the actions of a Middleware. 

`pure` and `undo-able` are Middleware but so is this:  `(path [:some :path])`. Ohh, look parameters.

`path` is known as a `Middleware Factory`.  A function which returns Middleware, once you give it some parameters. It doesn't matter what it does for the moment.

Usable like this:
```Clojure
(def middle-w   (comp (path [:some :path]) pure undoable))   ;; 3 step pipeline
```

#### 6. Ordering 

It turns out `pure` and `undoable` are independent of each other. Put them in any order. 
```Clojure
(comp  pure undoable)   <= same =>   (comp  undoable pure)
```

But `path` is dependent on `pure` being "applied before" it in the pipeline. This is okay:

```Clojure
(comp  (path [:some :path]) pure)      ;; correct: pure first, then path
```
But this is the wrong way around:
```Clojure
(comp  pure (path [:some :path]))       ;; fail: path first, then pure
```

Wait what?  `path` appears AFTER (to the right of) `pure` in the version marked correct. Yes, true. But remember, `comp` applies its parameters right to left.

```Clojure
((comp count str inc) 99)      ;; right-to-left:  first inc, then str, then count
;; => 3
```

Okay, so at this point, we understand how to __use them__! 

That's about 90% of battle. 

Next you can look into how to write them yourself. 