With a re-frame app, there's three things to test:
 1.  event handlers
 2.  subscription handlers
 3.  views

## Event Handlers - Part 1

We'll start with Event handlers because they are the easiest to test. They are nice pure functions.    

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

With this setup, the testing process for `my-handler` is straightforward because it is a pure function.  

Your tests will pass in certain values for `db` and `v`, and then test that it returns the right (changed) `db`.  Fairly standard stuff.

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

How do we test this sucker?  Let's first try the trick of splitting into a function and registration. 
```
(defn get-completed-count
  [app-db _]
  (reaction (completed-count (:todos @db))))

(register-sub
  :completed-count
  get-completed-count)
```

Hmm. `get-completed-count` isn't a pure function. It takes an reagent/atom (`app-db`) as a parameter, and returns another (via that `reaction`).  So, yes, there's stuff in, stuff out.  But they aren't values, they are atoms.

Kinda pure, in an off-white sort of way. If it was on a paint chart, they'd call in "Arctic Fusion" to indicate its proximity to white, while hinting at taints. Not nearly as tainted as "Corinthian Column", of course. But definitely not "white".

Okay, fine, we could create tests by passing in `reagent/atoms` holding the right values and then checking the values in what's returned. That would work.  Some pragmatic types may approve. 

But let's assume that's not good enough. Let's refactor for pureness:

First step in refactor, create a pure function which does the work ... 
```
(defn completed-count-handler
   [db v]           ;; db is a value, not an atom
   ..... return a value here based on the values db and v)
```

Second step in refactor, register using a reaction wrapper which passes in the value inside `app-db`. 
```
(register-sub  
  :completed-count  
   (fn [db-atom v]  (reaction (completed-count-handler @db-atom v))))
```

Now we have a nice clean, pure `completed-count-handler`.  And testing becomes easy. 

## Views - Part 1

Okay, so Views can be the trickiest. 

If a View has a [Form-1](https://github.com/Day8/re-frame/wiki/Creating-Reagent-Components#form-1-a-simple-function)  structure then it is fairly easy to test because it will be a pure function.  

```
(defn greet
   [name]
   [:div "Hello " name])

(greet "Wiki")
;;=> [:div "Hello " "Wiki"]

```

You pass in parameter values to the function and check the data structure returned for correctness. 

What's returned is hiccup, of course. So how do you test hiccup for correctness?  Remember it is just a clojure data structure - vectors containing other vectors and maps, etc.  Perhaps you'd use https://github.com/nathanmarz/specter to check on the presence of certain values and structures? Maybe.


## Views - Part 2

But what if the View has a subscription (via a [Form-2](https://github.com/Day8/re-frame/wiki/Creating-Reagent-Components#form-2--a-function-returning-a-function) structure)? 

```
(defn my-view
   [something] 
   (let [val  (subscribe [:query-id])]        <--- a reactive value, prone to change
      (fn [something]                         <--- Form2 views return the render function
         [:div .... using @val in here])))
```

At this point, I don't have any tricks up my sleeve.  I don't have a "pure" way to test this.  

My only suggestion is to first setup  `app-db` ... then, in your test, call the `my-view` (twice because it is a function returning a function), and then check the value returned. Which is all possible but messy.

So we've stumbled at the last hurdle, but prior to this, the story was good.


