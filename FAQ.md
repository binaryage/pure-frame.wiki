### 1. Why Can't I access Subscriptions From Event Handlers

**Question**

Those pesky re-frame "rules" say I can only access subscriptions in components, and not in event handlers. But, in my event handlers, I need to use the same query. Why can't I use a subscription in there?  I am the Che Guevara  of the reagent world, and I will not be oppressed by their filthy capitalist, pig dog rules!!!

**Answer**

Think about a subscription handler as having two parts: 
   1.  A query function  `(db) -> val`. 
   2.  some `reaction` wrapping around the outside 

That `reaction` wrapping part is for when you need "a stream" of updates over time. Components need to be told when "app-db" changes (so they can rerender).

But event handlers don't need a stream. They need a one-off value, based off the db param supplied.

In fact, if you do try to use a subscription in an event handler, you'll get a memory leak.  The `reaction` won't get properly `disposed` (which is automatically done for you when a Signal chain feeds through into a component). 

So, if you find yourself needing to query `db` in your event handlers, and wishing you could use a subscription:
   - factor out the reusable query into a function
   - within your subscription, use that function, and wrap it in a reaction
   - within your event handlers, call the function directly.

Sketch:

```clojure
(defn my-query
   [db v]
   .....)   ;; return some interesting value based on db

;; a subscription handler
;; needs to produce a "stream" of changes, based on my-query
(register-sub 
  :some-id
  (fn [app-db v]
    (reaction (my-query @app-db v)))) ;; use my-query with @app-dp, wrapped in reaction

;; an event handler
;; needs to perform the query once, to obtain a value.
(register-handler
  :h-id
  (fn [db v] 
    (let [calc   (my-query db v)]        ;; use my-query to get a one off value
       .... use calc)))
```

So now `my-query` is available for use by event handlers, free of the `reaction` wrapping. 

And, yes, come the revolution, I'm sure we'll be the first ones against the wall. :-)

### 2. Can I Use A Subscribe in A Subscription Handler?

**Question**

I'd like to call one subscription in another subscription handler. Is that okay?  If so, how should I do it?

**Answer**

Yes, it is fine to do that. Here's an example: 

```clojure
(register-sub
  :data
  (fn [db _] (reaction (:data @db))))

(register-sub
  :sort-order
  (fn [db _] (reaction (:sort-order @db))))

(register-sub
  :filter
  (fn [db _] (reaction (:filter @db))))

(register-sub
  :table-data
  (fn [db _] 
    (let [data          (subscribe [:data])                ;; <--- subscribe used here
          type-filter   (subscribe [:filter])              ;; <--- and here
          sort-order    (subscribe [:sort-order])]         ;; <--- and here

    ;; the final returned reaction uses returns from the suubscribe calls above
    ;; remember to deref the returned values
    (reaction (sort-by @sort-order (filter #(= (:type %) @filter) @data)))))
```

Note: in the above, the `subscribe` calls are **not** themselves inside a `reaction`. Rather the return of these calls is used in the final reaction.  **The following version is the wrong way to do it:**:

```clojure
(register-sub
  :table-data
  (fn [db _] 
    (reaction                  ;; <---  reaction wraps calls to subscribe - IS WRONG
      (let [data          (subscribe [:data])                
            type-filter   (subscribe [:filter])              
            sort-order    (subscribe [:sort-order])]         
      (sort-by @sort-order (filter #(= (:type %) @filter) @data)))))
```

### N. Can I Add An FAQ Entry?

**Question**

I'd like to add an FAQ question and answer. Can I do that?

**Answer**

Yes, please put one here if you think it useful!  Then open an issue to get it reviewed.  Many Thanks!!

