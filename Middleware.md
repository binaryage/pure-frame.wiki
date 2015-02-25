Middleware wraps handlers, providing a composable pipeline.  

We use middleware so the handlers
themselves are kept as simple as possible.  In particular, the handlers can be kept as pure functions.

My attempt to explain middleware, by skirting around the hard bits, is as follows ...

1.  notice that re-frame supplies you with some standard middleware: 

 - pure:   the handler gets a value for the database, not an atom. Is expected to return the new value.
 - undoable:  stores a checkpoint of the pre-handler-run state, so that you can later undo!
 - validate:  you give it a function f which will update the 'db' value, with warnings and errors.

2.  notice that you can use "comp" to compose middelware (make a pipeline), like this:

  ```Clojure
  (def midware  (comp undoable pure (validate some-fn)))   ;; midware is a function
  ```
3. Imagine that you have a pure handler:

  ```Clojure
  (defn my-handler
    [db v]
    (assoc db :some-key 42))
  ```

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

## Deeper Understanding

Middleware factories do your head in initially, because they can involve a function,
returning a function, returning a function.
So I'd strongly suggest NOT trying to understand how they work, and instead just
learn how you can compose and use them.

Sooner or later you might have to work them out more deeply, at which point, I'd suggest you
start by reading this explanation (go to "Handlers and Middleware"):
   http://www.flyingmachinestudios.com/programming/boot-clj/