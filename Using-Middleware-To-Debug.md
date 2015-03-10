This page describes good techniques for debugging event handlers.

Event handlers are fairly central to a re-frame app. Only they can update `app-db`, to "step" an application "forward" from one state to the next. 

Approx three kinds of bugs happen: 
1. an exception gets thrown 
2a. a handler does not mutate `app-db` correctly 
2b. a handler downright corrupts `app-db`

## 1. An Exception Is Thrown

Under the covers, re-frame uses `core.async` and, while it is wonderful, core.async produces a special kind of hell when in comes to stack traces.  After an exception passes through a `go-loop` the stack is unusable. You have no idea where the exception was thrown.

So, ... to end up with a useable, informative stack and have some chance of debugging a problem, you'll have to intercept any exception thrown in an event handler, and report it **before** that exception makes it back back up the calling chain into core.async. 

Luckily, we can easily use middleware for that: add a middleware called `log-ex` to all your handlers so that exceptions are printed to console before they are mangled beyond repair. 

Here's what it looks like (will be standard in v0.3.0):
```
(defn log-ex
  [handler]
  (fn log-ex-handler
    [db v]
    (try
        (handler-fn db v)     ;; call the handler with a wrapping try
        (catch :default e     ;; ooops
          (do
            (.error js/console e)
            (throw e))))))
```
Complete double dutch to you?  There are other pages which show you how to use and write middleware.

How do I add this `log-ex` middleware?   

Use the 3-arity version of register-handler:
```
(register-handler 
    :my-event-id
    log-ex      ;;  <----  middleware for my-handler !!!
    my-handler)
```

Now, every time `my-handler` throws, I see a sane stack trace printed to console. 

We'd want to have this middleware on every handler. 

## 2a. Updating Correctly

You wonder: did a handler make the right changes to `app-db`?

The `debug` middleware can help with your assessment. It shows, on `console.log`:
1. the event:   `[:attempt-world-record true]`
2. the `db` changes made by the handler in servicing the event.

Regarding point 2, `debug` uses `clojure.data/diff` to compare the state of `db` before the handler was run, with the state of the `db` after it had run. If you [look at the docs](https://clojuredocs.org/clojure.data/diff), you'll notice that `diff` returns a triple, the first two of which will be displayed in `console.log`.  

So now we have two middleware that really should be put on every handler: 

A the top of our `handlers.cljs` I might define:
```
(def standard-mw  [log-ex debug])
```

And then for every handler, add this middleware collection: 
```
(register-handler 
    :e-id
    standard-mw      ;;  <----  middleware !
    a-handler-fn)
```

But wait. I don't want that `debug` hanging about at production time.  And at production I might now want 

## In A Nutshell 

I'm going to be proposing that you every one of your event handlers k like this:

## debug 


## Schemas


(def schema
  {:todos   (s/both (s/pred map?) (s/pred sorted?))
   :showing (s/enum :all :done :active)
   ;; :mistake (s/enum :one :two)   ;; add this bogus schema item, then watch the errors in the console
   })


(defn valid-schema?
  [db]
  (let [res (s/check schema db)]
    (if (some? res)
      (.error js/console (str "schema problem: " res)))))

