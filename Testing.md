With a re-frame app, there's three things to test:
 1.  event handlers
 2.  subscription handlers
 3.  views

## Event Handlers - Part 1

Event handlers are the easiest to test. They are nice pure functions.    

First, create an event handler like this:
```
(defn my-handler
    [db v]
    ... return a modified version of db)
```

Then, register it in a separate step:
```
(register-handler  :some-id   [some-middleware]   my-handler)
```

With this setup, the testing process for `my-handler` is straightforward because it is a pure function.  Your tests will give certain values for `db` and `v`, and then test that it returns the right (new) `db`.  Fairly standard stuff.

## Event Handlers - Part 2

Event handlers mutate app state. In fact, they are the **only** way that state can be changed.  But are they doing it correctly? 

I'd strongly recommend defining a [Prismatic Schema](https://github.com/Prismatic/schema) for the structure in `app-db` and then checking it after every, single event handler. Every single one. Then you'll have a certain kind of testing/debugging happening for free. All the time.

If you use middleware, this is easy to implement.  For a complete example, look at the todomvc example:
  - [define a Schema](https://github.com/Day8/re-frame/blob/2ba8914d8dd5f0cf2b09d6f3942823a798c2ef5c/examples/todomvc/src/todomvc/db.cljs#L6-L28) for the value in `app-db`
  - [create some middleware](https://github.com/Day8/re-frame/blob/2ba8914d8dd5f0cf2b09d6f3942823a798c2ef5c/examples/todomvc/src/todomvc/handlers.cljs#L11-L19)
  - [add the middleware](https://github.com/Day8/re-frame/blob/2ba8914d8dd5f0cf2b09d6f3942823a798c2ef5c/examples/todomvc/src/todomvc/handlers.cljs#L46) to your event handlers 

## Subscription Handlers 

Let's consider this subscription handler taken from [the todomvc example](https://github.com/Day8/re-frame/blob/master/examples/todomvc/src/todomvc/subs.cljs):

```
(register-sub
  :completed-count
  (fn [app-db _]
      (reaction (completed-count (:todos @db)))))
```

How do we test it?  After all that doesn't appear to be a pure function. It takes an reagent/atom (`app-db`) as a parameter, and returns another.  Okay, our tests could test by passing in atoms and checking results, i guess. 

Ir with a small refactor we get get back to pure functions and it all becomes much easier. 

First step in refactor, create a pure function which does the work ... 
```
(defn completed-count-handler
   [db v]           ;; db is a value, not an atom
   ..... return a value here based on the values db and v])
```

Second step in refactor, register using a reaction wrapper. 
```
(register-sub  
  :completed-count  
   (fn [db-atom v]  (reaction (completed-count-handler @db v))))
```

Now we have a nice clean, pure `completed-count-handler`.  And testing is easy. 

## Views - Part 1

Views are the trickiest. 

If the view only takes parameters (has no subscriptions) then it is fairly easy to test because it will be a pure function.  

You just pass in values to the function and check the data structure returned (hiccup). 

But if the view has a subscription,  then I don't have a "pure" way to test.  Currently, you'll have to first setup  `app-db` ... which is possible by messy.
That means:
   - check that your `app-db` is always in a correct state.  We want correctly structured data please. 
   - check that your 

So the testing process involves Testing a re-frame app 