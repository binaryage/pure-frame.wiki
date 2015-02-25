re-frame allows you to wrap `handlers` in Middleware.


Middleware can "do stuff" at two times:
 - prior to your handler being called. They can either side effect in some way, or modify the parameters eventually given to your handler.
 - after your handler is called. They can either side effect in some way, or modify the return value from your handler. 

If that makes no sense, don't worry, it soon will.

The nice thing about middleware is that is can be composed into a pipeline. Each individual piece of middleware can do one simple job, but multiple of them can be composed into a pipeline. 

If necessary, you could write your own middleware and add it into a pipeline. Logging maybe.

We want lovely simple handlers, right?  As simple as possible.  Middleware is the means by which we achieve this.

## Example: Pure

Of particular interest, is that `pure` (a middleware) allows you to write your handlers as pure functions.

By default, re-frame handlers are given the  `app-db` `ratom` which is powerful, of course, because it means a handler can side effect all over the place if it wants to.

But we generally don't want that power.  We prefer simplicity.  We want to write our handlers as pure functions which take two values (db and event), and return a value (the new db).  It makes testing and understanding so much easier if we can write in that way. 

## Avoiding The Hard Bits

What follows is my attempt to explain middleware, by carefully running away from anything hard to understand.  Follow the following N point plan to middleware enlightenment: 

#### 1. Notice The Standard Middleware

re-frame supplies you with some middleware out of the box: 

 - pure:  allows you to write pure handlers. 
 - undoable:  allows you to store the current value in `app-db`, so you can later undo!
 - validate:  Will apply a function f to the result produced by a pure handler. It might inspect the 
   new state, and produce warnings and errors. These checks and updates which have to be performed after
   each change in state. Notice this middleware does its job AFTER the handler has run.
 - path:  sometimes a handler (or groups of handlers) modify a certain sub-tree of the `app-db`. 
   This middleware you can present those handlers with ONLY that part of the over db, allowing them 
   to modify only that part.

#### 2. Middleware Are Functions

They are functions which turn handlers, into handlers. 

You pass in a handler as a parameter, and they return another handler, which is a new version of the handler you passed in. 

You can `register-handler` this returned handler if you want to. Its just a handler.

That's it.  My work here is done.  Honestly, the rest is just commentary on that point. 

#### 3. An Example

Imagine you start by writting a NON-PURE handler:

```Clojure
(defn delete-handler-1
  [app-db [_  key-to-delete]
  (swap! @app-db dissoc key-to-delete))   ;; get rid of that key from `app-db`

;; register it
(register-handler
   :delete-item
   delete-handler-1
``` 

Hmm. It works, but that handler sucks. All that side-effecty-ness -- I feel dizzy and nauseous.

Let's write a pure version:

```Clojure
(defn delete-handler-2
  [db [_  key-to-delete]
  (disassoc db key-to-delete))
``` 

Brilliant.  Okay, so we prefer that version.  Because it is self contained, it is easy to understand and test. 

But it doesn't work if I `register-handler` that version does it.  So, I need to use some middleware:

```
(register-handler
   :delete-item
   (pure delete-handler-2))    ;; <== pure used here
```

Look at how we used `pure` in `register-handler`.  Remember that middleware:
  - is a function
  - you give it a handler and it returns a handler

```
(pure delete-handler-2)    ;; returns a new handler (which wraps delete-handler-2)
```


#### 3. It Gets Better
   
2.  Notice that you can use "comp" to compose middelware (make a pipeline), like this:

  ```Clojure
(def midware  (comp undoable pure (validate some-fn)))   ;; midware is a function
  ```
3. 

4. Apply the composed middleware to my-handler:

  ```Clojure
  (def my-handler* (midware my-handler))    ;;  "my-handler"  wrapped in middleware
  ```

  I could call `my-handler*` just like I can call the original `my-handler` (except `my-handler` expects a value as the first parameter, not an atom): 

  ```Clojure
  (my-handler* app-db [:some-key 23])    ;;   
  ```

5. because `my-handler*` is just a handler, I can register it:

  ```Clojure
  (register
    :some-id
    my-handler*)
  ```

6. you are more likely to use this form where you supply the two separately.

  ```Clojure
  (register
    :some-id
    midware        ;; the middleware
    my-handler)    ;; the handler
  ```

## The Hard Bits 

Middleware factories do your head in initially, because they can involve a function,
returning a function, returning a function.

So I'd strongly suggest NOT trying to understand how they work, and instead just
learn how you can compose and use them.

But, sooner or later you might need to write your own, at which point, I'd suggest you
start by reading this explanation (go to "Handlers and Middleware"):
   http://www.flyingmachinestudios.com/programming/boot-clj/

