**This page is a WIP. It refers to unreleased features in v0.3.0. **

**It is a mess and everything might change. It will be a waste of your valuable time**


Signal Graph As A Data Structure
--------------------------------

Hiccup like ...

`[f :something g]`   to be interpreted as :

```
(let [p1 (subscription :something)
      p2 (reaction (g db v))]
(rection (f p1 p2 ))
```

Imagine we have:
```
(defn from-path 
  [path _]
  (comp #(get-in %1 path) deref))    ;; a function which extracts from an atom.
```

Then:
`[f  (from-path [:a :b])]`   to be interpreted as :

```
(let [p1 (reaction (from-path [:a :b]))]
   (reaction (f p1)))
```

Maybe:
`[f  [sub-fn  XXX  XXX]]`   to be interpreted as :

Confusing issues:
  - how do used-subscriptions get parameters. Need a way to pass in a transformed `v`
  - a wrapper? It will be called with db and v, it then calls 

Almost seems like a wrapper which takes (db and v) and produces a new db and v)  Middleware.

Need a way to 'adapt' [db v]  

> Data is the ultimate late binding.


But how to pass parameters to subscriptions?  Parameters might be drawn from the event-v

But a subscription is just a vector too. 

A subscription is just a function which gets called with the right parameters. and wrapped in a 

So you might have to adapt the v supplied to this handler, to what is expected to another. 


`[f  [s a b] g]`    but for the function `s` might need to adapt v.



Words ... 





Subscriptions allow data to flow from `app-db` into `reagent components`

```
app-db   --->  subscriptions --> components 
```

Subscriptions query against `app-db` and produce "derived data".  But this data is reactive - when `app-db` changes the data in your subscription also changes.

If `app-db` was a normal database, then our query might look like this: 
    `select * from options where status="sexy"`

The subscription version of that would be:
    `(subscribe [:sexy-query])`

Wait, what?  That's just a call to a function with a keyword argument, where is the query?

Sorry, you have to write it.  There's no nice declarative SQL query language going on here unfortunately. 

You will need to:
  1.  write a subscription handler -- performs the query
  2.  register it - so that subscribe knows about it

## Step 1: Writing A Handler

The template for writing any subscription handler is:
```
(defn my-sub-handler
  [ratom [_ p1 p2]]       ;; app-db, and a vector of params
  .....  return a computation involving @ratom)
```

Notice that the parameters to a handler are always:
  - a ratom - `app-db`
  - a vector of parameters, with the first being the event id (generally ignored)

A version which performs the sexy query might be:
```
(defn my-sexy-handler      ;;   select * from options where status="sexy"
  [ratom _]                ;; given app-db, no params
  (let [sexy?  #(= "sexy" (:status %))]
     (filter sexy? (:options @ratom))))   
```
For future reference, notice the deref:  `@ratom`

Usage:
```
(def a (atom {:options [ {:name "Land Cruiser" :status "big"}  
                         {:name "Aston Martin" :status "sexy"}  
                         {:name "Yaris"        :status "value"}]}))

(my-sexy-handler a)
;; =>  ({:name "Aston Martin" :status "sexy"} )     ;; only one sexy!!
```

## Step 2: Registration 

Use re-frame's `re-frame.core/register-sub`:
```
(register-sub :sexy-query  my-sexy-handler) 
```

That links an identifier, `:sexy-query`, with a handling function, `my-sexy-handler`, so that later `subscribe` knows what queries exist, and what functions perform them. 

## Step 3: Using Subscriptions

Only `components` use `scriptions`. 

`components` have the job of turning data into Hiccup, and subscriptions are how they source their input data.

Let's write a `component`:
```
(defn sexy-cars-view                             ;; turns car data into Hiccup
   []                                            ;; let's query for sexy cars
   (let [cars  (subscribe [:sexy-query])]        ;; cars acts like a ratom
     (fn renderer
       [:div
        (XXXX)])))
```

XXX stress that we must deref cars 
XXX stress Form2 

## Not Very General 

Our query is embarrassingly limited.  Only sexy cars!  What if we wanted "value" cars?

We'd prefer our query to be more like:
  `select * from options where status=%1`   where %1  is some argument.

So we need a parameterised version: 
```
(defn cars-query-handler                 ;;   
  [ratom [_ status]]                     ;;  <--- one parameter
  (let [stat?  #(= status (:status %))]
     (filter stat? (:options @ratom))))
```

Register it:
```
(register-sub :cars-query  cars-query-handler)   
```

Use it in a component:
```
(defn sexy-cars-view
   []                                            ;; let's query for sexy cars
   (let [cars  (subscribe [:cars-query "sexy"])] ;; <--- parameter is passed via vector
     (fn renderer
       [:div
        (XXXX)])))
```

Before it was:  `(subscribe [:sexy-query])`

Now it is `(subscribe [:cars-query "sexy"])`.  Notice how the query now has a "sexy" parameter.

## Another Example 

Here's another handler which does no computation. It is more of an accessor:
```
(defn get-a-b
  [ratom _]                    ;; given app-db
  (get-in @ratom [:a :b]))     ;; reach down into the app and get 
```

```
(def ratom (atom  {:a  {:b 42}}))

(get-a-b ratom)
;; => 42
```
It extracts values, at depth, from our map. 

Notice though that we are cheating slightly with that last call. We only supply one parameter, but strictly speaking `query-path-a-b` takes two (but ignores the second one).  Of course, javascript is fairly permissive in this regard, so we are all good. But I just wanted to be clear what arity trick we were pulling.  

Because these sorts of extraction tend to be fairly common, let's write a helper ...

## Building Blocks - `from`

`from` is an interesting, useful and simple:
```
(defn from    ;; extract-path-from-atom
  [path _]
  (comp #(get-in %1 path) deref))    ;; return a function which extracts from an atom.
```

So `from` is a pipeline of `deref` and a `get-in`. Two standard library functions. 

That `deref` is there, because this `from` expects it's parameter to an atom of some kind. 

See it in action:
```
;; create a new function
(def get-a-b  (from [:a :b]))

;; we'll need a demo atom 
(def  ratom  (reagent/atom {:a {:b 42}}))

;; call our new function
(get-a-b  ratom)
;; =>  42

;; if I didn't use "from", I could have written it longhand like this:
(defn get-a-b
  [ratom _]
  (get-in [:a :b] @ratom))
```

So `from` is a way of creating a functions which, given a path, extract values from ratoms.

I can use it to register simple "accessor" subscription handlers:
```
(register-sub :get-a-then-b (from [:a :b]))   ;; nice and neat
```

Okay, so `from` is a useful helper when we're doing simple stuff.  We'll be using it again in a minute, in a different way. 

But first ...

## Outrage Time

Wait on a minute!! Subscriptions are meant to be reactive. But clearly that isn't true, right?

For a computation to be reactive, it has to recalculate when `app-db` changes.  And that would mean wrapping the computation in a `reaction`.

So shouldn't we be writing our subscription handlers like this: 
```
(defn query-path-a-b
  [ratom _]                    
  (reaction (get-in @ratom [:a :b])))    ;; <-- wrapped in a reaction !!!
```

Answer:  to save on boilerplate, and promote B&O minimalism, re-frame wraps your handler in a reaction automatically. For free.

Your response:  excellent, I'll be saving about 10 characters of typing per handler!! Every bit counts. More importantly, less clutter is good.

Not so fast.  While this is brilliant for most cases, there are some more complicated cases where you will need to be careful, and perhaps use an a

## Creating a Signal Graph 

Let's go back to our more complicated 

```
(register-sub
   :a-key
   [(from :todos) (from :select-key) f] 
   (fn [todos select-key]
      (sort @select-key @todos)))
``` 

```
(register-sub
   :a-key
   (comp #(get-in path %1) deref) 
   (fn [db]
      
```

XXX talk about reaction around the outside.  Subscription handlers are "wrapped" in a `reaction` so that changes to `app-db` flow through. 

XXX 


## The new 3-arity form 

```
(register-sub 
    :id 
    [XXXXX]
    (fn [XXXX] 
      ))
```

```

```
```
(reagent.ratom/make-reaction (call-with-app-db f)
```


2015-03-09
--------------------------


(register
  :id
  [f g h]       ;; a registration supplies
  (fn [a b c]
    .....))


where a <-  (reaction (f db))
where b <-  (reaction (g db))

(def f (comp (from [:a :b]) deref))     ;; call this  (db-at :path :into :db)


;; So subscribe is going to take "parameters", but how:
;;   1.  A subscription, but what then about parameters?should it always simply be a subscription
;;   2.  A function which is given db and which returns a reactive


So subscribe will not be taking other subscriptions.  But it will be taking, 


But how then d 

(defn subscribe
  "returns a reagent/reaction which observes a part of app-db"
  [v]
  (let [key-v       (first-in-vector v)
        handler-fn  (get @key->fn key-v)]
    (if (nil? handler-fn)
      (warn "re-frame: no subscription handler registered for: \"" key-v "\".  Returning a nil subscription.")
      (handler-fn app-db v))))

;; does register store the functions to call?
;; yes; it stores a vector of N functions.
;; if calls each, passing in db, and turns it into a reaction
;; it then calls the first function and passes in the others.
;;
