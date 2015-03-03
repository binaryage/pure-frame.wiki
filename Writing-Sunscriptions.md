**You shouldn't be here.  This page is a WIP.  It also refers to alpha features in v0.2.0**

Subscriptions allow data to flow from `app-db` into `reagent components`

```
app-db   --->  subscriptions --> components 
```

Subscriptions query against `app-db` and produce "derived data".  But this data is reactive - when `app-db` changes the data in your subscription also changes.

If `app-db` was a normal database, then our query might look like this: 
    `select * from items where status="sexy"`

The subscription version of that would be:
    `(subscribe [:sexy-query])`

Wait, what?  That's just a call to a function with a keyword, where is the query?

Sorry, you have to write it.  There's no nice declarative SQL query language here unfortunately. 

You will need to:
  1.  Write a subscription handler
  2.  register it. 


The template for writing any subscription handler is:
```
(defn my-sub-handler
  [ratom]     ;; given app-db
  .....  return a computation involving @ratom)
```

A real version might be:
```
(defn my-sexy-handler      ;; think:  `select * from items where status="sexy"
  [ratom]                  ;; given app-db
  (let [is-sexy #(= "sexy" (:status %))]
     (filter is-sexy (:items @ratom))))   
```

Notice the deref of @ratom.

After that you register it:
```
(register-sub 
   :sexy-query
   my-sub-handler)
```

XXX talk about reaction around the outside

XXX Components use scriptions. They turn data into Hiccup, and subscriptions are how they source their input data.


## Writing A Subscription Handler


Subscription handlers are "wrapped" in a `reaction` so that changes to `app-db` flow through. 

A very simple example is:
```
(defn extract-a-b
  [ratom]
  (get-in [:a :b] @ratom))
```

## Building Blocks - `from`

`from` is an interesting, useful and simple:
```
(defn from    ;; extract-path-from-atom
  [path]
  (comp #(get-in %1 path) deref))    ;; return a function which extracts from an atom.
```

So `from` is a pipeline of `deref` and a `get-in`. Two standard library functions. 

See it in action:
```
;; create a new function
(def extract-a-b  (from [:a :b]))

;; create an atom to work with
(def  ratom  (reagent/atom {:a {:b 42}}))

;; use it our new functions
(extract-a-b  ratom)
;; =>  42

;; if I didn't use "from", I could have written longhand like this:
(defn extract-a-b
  [db]
  (get-in [:a :b] @db))
```

**So `from` is a way of creating a functions which extract values from ratoms.**


```
(def extract-todos (pull [:todos])
(register-sub
   :todos
   (from [:todos]))
```

Create a Signal graph 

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