re-frame allows you to wrap `handlers` in `Middleware`.

Fascinating!! But what is Middleware?  And why would I use it?

## Why Middleware?

We want lovely simple event handlers, right?  As simple as humanly possible.  Middleware is the means by which we achieve this.  

Middleware allows us to factor out common tasks, hide complexity and introduce further steps into the "Derived Data, Flowing" story. 

## What's Middleware?

Ahh, so this one is harder to answer. In fact, I'll spend the rest of this document trying. 

> The term Middleware refers to a set of conventions that programmers adhere to so that they can flexibly create domain-specific function pipelines. 

Beautifully terse, and wonderfully accurate, and completely useless ... unless you __already__ know what Middleware is.

## Unpacking "Middleware"

__The__ single biggest impediment to learning `Middleware` is its name - so damn misleading. It is the exact opposite of what it should be.

`Middleware` has nothing to do with the middle, and everything to do with the outside. Seriously, it should be called `Outsideware`.  Unfortunately I don't have enough seniority to change the entire computer industry (yet!), so we'll stick with their annoying name for the moment. 

Think about it this way:  your `handler` is like a piece of ham. And `Middleware` will be like the bread either side, which makes the sandwich.  

Follow the following N point plan to achieve Sandwich enlightenment: 

#### 1. Notice The Standard Middleware

re-frame supplies you with some middleware out of the box: 

 - pure:  allows you to write pure handlers. important! 
 - undoable:  allows you to store the current value in `app-db`, so you can later undo!
 - validate:  this one gives us more derived data flowing.
 - path:  a convenience. Simplifies our handlers.
 - apply-event:  a convenience. More readable handlers.

#### 2. Realise Middleware Are Functions

They are functions which turn handlers, into handlers.

You give a `handler` as a parameter to `Middleware`, and it will return a `handler` - a new version of the handler you passed in. 

You could `register-handler` this returned handler if you wanted to. Its just a handler.

#### 3. See An Example

Imagine you start by writing a NON-PURE handler:

```Clojure
(defn delete-handler-1
  [app-db [_  key-to-delete]]
  (swap! @app-db dissoc key-to-delete))   ;; get rid of that key from `app-db`

;; register it
(register-handler
   :delete-item
   delete-handler-1
``` 

Hmm. It works, but dear oh dear, the side-effecty-ness!!  I feel dizzy and nauseous.

Let's quickly make the world right, and pen a pure version:

```Clojure
(defn delete-handler-2
  [db [_  key-to-delete]        ;; db is not an atom, it is a value (the map in the atom)
  (dissoc db key-to-delete))    ;; presumably the return value is put back in the atom. Shrug.
``` 

So much better. Easy to understand and test. But, now we have another problem.  We can't supply this piece of pure perfection to `register-handler` because it has the wrong calling convention. 

Middleware to the rescue. We do this:
```
(register-handler
   :delete-item
   (pure delete-handler-2))    ;; <== pure used here !!
```

`pure` is Middleware, right?  And remember that Middleware:
  - is a function
  - you pass in a handler and it returns a handler

```
(pure delete-handler-2)  ;; returns a new handler (which wraps delete-handler-2)
```

`pure` is the bread.  `delete-handler-2` is the ham. 

Do you remember back in the day, when you thought OO was cool? So young and foolish. Your head was full of GOF Design Patterns ... like "The Adapter Pattern"?  Well, `pure` is an adapter.  Luckily, those days weren't a complete loss. 

But not all Middleware are adaptors.

#### 3.Grasp Composition

The nice thing about `Middleweare` is that multiple of them can composed into a multi-step pipeline. 

Each individual piece of `Middleweare`  can do one simple job, but multiple of them can be easily combined in myriad ways.

In fact, shortly, by following a couple of rules, you'll be writing your own `Middleweare` and adding it to pipelines. Some Logging Middleware, maybe.

Middleweare composes via `comp`
```
(def undo-pure   (comp pure undoable))    ;; or   (comp undoable pure)
```

`undo-pure` is plain old MiddleWare.  For the moment, forget that it is a pipeline of two Middleweare. See if just as you saw `pure` by itself.  We could do this:

```
(register-handler
   :delete-item
   (undo-pure delete-handler-2))    ;; <== used the same way we used pure


(register-handler
   :delete-item
   undo-pure             ;; you are allowed to supply using 4-arity
   delete-handler-))   
```

What does `undoable` do?  Well, it side effects. Prior to your handler being called, `undoable` will store the current value in `app-db` so that it can later be restored (via an undo). 

`pure` was an adaptor. `undoable` side-effects. Both are middleware. And they compose via `comp`. 

## Middleware Factories 

Sometimes you need to parameterise the actions of a MiddleWare. 

`pure` and `undo-able` are MiddleWare, and so is `(path [:some :path])`. Look parameters.

`path` is known as a Middleware factory.  A function which returns MiddleWare, once you give it some parameters. It doesn't matter what it does for the moment.  

Usable like this:
```
(def middle-w   (comp  (path [:some :path]) pure undoable))    ;; three step pipeline
```


## Ordering 

It turns out `pure` and `undoable` are independent of each other. Put them in any order. 
```
(comp  pure undoable)   <= same =>   (comp  undoable pure)
```

But `path` is dependent on `pure` being "before" it in the pipeline. This is okay:

```
(comp  (path [:some :path]) pure)      ;; pure first, then path
```
But this is the wrong way around:
```
(comp  pure (path [:some :path]))       ;; path first, then pure.  No!
```

Wait what?  `path` appears AFTER `pure` in the correct version.  Yes, but `comp` applies its parameters right to left. 

```
((comp count str inc) 99)      ;; inc, then str, then count
;; => 3
```

Okay, so at this point, we understand how to __use them__! 

## How They Work

 

Middleware factories do your head in initially, because they can involve a function,
returning a function, returning a function.

So I'd strongly suggest NOT trying to understand how they work, and instead just
learn how you can compose and use them.

But, sooner or later you might need to write your own, at which point, I'd suggest you
start by reading this explanation (go to "Handlers and Middleware"):
   http://www.flyingmachinestudios.com/programming/boot-clj/

## Example: Pure

Of particular interest, is that `pure` (a middleware) allows you to write your handlers as pure functions.

By default, re-frame handlers are given the  `app-db` `ratom` which is powerful, of course, because it means a handler can side effect all over the place if it wants to.

But we generally don't want that power.  We prefer simplicity.  We want to write our handlers as pure functions which take two values (db and event), and return a value (the new db).  It makes testing and understanding so much easier if we can write in that way. 