In this intermediate Reagent tutorial, we answer the question: when do Components render and why?  

## Components Are Reactive

Reagent Components are "reactive" in the following way:
  - each Component has a render function 
  - this render function turns `input data` into `hiccup`  (HTML)
  - render functions are **rerun** when their `input data` changes, producing new hiccup
  - that new hiccup is "interpreted" by Reagent and ultimately results in new HTML

It is this whole **re-running** the renderer function thing that makes a Component reactive. It "reacts" to changes in its "inputs", producing a new output.

### Reactive To What?

So, what are these `inputs`?  What things, when changed, trigger a rerun of a Component's renderer?

There's are two kinds of `input data`: 
  - `props`
  - `ratoms`  

As we'll soon see, these two kinds of input are not quite equal. There are subtle differences in the way they trigger.

## 1. Props

The first of these `inputs` is called `props`. 

Consider this Component:
```clj
(defn greet
  [name]          ;; name is a string            
  [:div "Hello " name])
```

`name` is a `prop` (short for property).  It is a string value.  In our clojurescript/Reagent world, it takes the form of a parameter to the Component renderer, `greet`. 

Each time the value of `name` changes over time, `greet` will rerender. Wait, what? How exactly can the value of `name` change over time - isn't it just a parameter? Don't parameters only ever get one value, when the function is called?

Well, you'll remember from previous tutorials that `greet` is going to be "promoted" to be the render function of a Component. As a Component renderer, it will get called at least once, but probably many, many times. So there will be the opportunity for `name` to have many values over time.  

To understand further, imagine we had a parent Component, which uses `greet`:
```clj
(defn greet-family
  [] 
  [:div 
    [greet "Dad"]
    [greet (str "Bro-" (rand-int 10))]])
```

When Reagent interprets the hiccup returned by `greet-family`, it will create 3 further components:  

  - a `:div` component, with two children.  
  - the 1st child will always be given the `name` "Dad". Always the same prop. 
  - the 2nd child will likely have a different value for `name` each time that `greet-family` renders. Perhaps "Bro-1" one time and "Bro-5" the next. Only 1 time in a 10 will it be the same as last time. 

After a renderer runs and produces hiccup, Reagent interprets it. When it processes the output of `greet-family`,  it will check to see if these 3 rerendered Components themselves need rerendering.  The test Reagent uses is a simple one: for each Component, have the `props` supplied "changed" since the last time they were rendered? 

If the `props` are different, then that Component's render will be called to create new hiccup.  But if the `props` to that Component are the same as last time, then no need to rerender it. 

Obviously, the `[greet "Dad"]` component is rendered by `greet-family` the same way each time, and will get the same `props` every time and, so, it will not need re-rendering.  It will render once, at the beginning, but never again, no matter how many times its parent `greet-family` is rerendered. 

On the other hand, `[greet (str "Bro-" (rand-int 10))]` will often get a different `name` prop. If `greet-family` rerenders, then that child component will often re-render too ... although about 1 time in 10 the prop this time will be the same as last time, and Reagent will determine that it doesn't need to be rerendered.

Which means we can now answer the question posed above - how can the value of `name` change over time for a given `greet` component?  Answer: when the parent Component re-renders, and supplies a new value as the `prop`.  

`props` flow from the parent. **A Component can't get new `props` unless its parent rerenders.** 


## 2. Ratoms

Let's now discuss the 2nd form of `input data` to a Component.  

This example is all a bit contrived ...
```clj
(def name  (reagent.ratom/atom "Bear"))    ;; Bear with me on this one

(defn greet-ratom
  []           ;; <--- no props     
  [:div "Hello " @name])   ;; notice that @
```

`greet-ratom` is going to return the hiccup  `[:div "Hello " "Bear"]`

Well, initially anyway, because initially `name` contains the string value "Bear".

Data is flowing into the render function via this `name` ratom.  Reagent will detect that this renderer has a ratom input, and it will watch that ratom for changes. 

If I were to `(reset! name "Grills")`, Reagent would detect the change in `name`, and it would rerun any Component renderer which is dependent upon it.  That means `greet-ratom` is rerun, producing the new hiccup `[:div "Hello " "Grills"]`.

Just so we're clear: a "data input" changes (the value in a ratom) and, then, the renderer is rerun to produce new hiccup.  The Component is reactive WRT to the ratoms it derefs.

## A Combination

So that was the basics.  Let's now look at how these things combine. We're going to consider a case involving two child components, and a parent. 

Child Component 1:
```clj
(defn greet-number
  "I say hello to an integer"
  [num]                             ;; an integer
  [:div (str "Hello #" num)])       ;; [:div "Hello #1"]
```

Child component 2: 
```clj
(defn more-button
  "I'm a button labelled 'More' which increments a counter when clicked"
  [counter]                             ;; a ratom
  [:div  {:class "button-class"
 	     :on-click  #(swap! counter inc)}   ;; increment the int value in counter
	     "More"])      
```

And, finally, a Form-2 parent Component which uses these two child components:
```clj
(defn parent
  [] 
  (let [counter  (reagent.ratom/atom 1)]    ;; the render closes over this state
    (fn  parent-renderer 
      []
      [:div 
        [more-button counter]            ;; no @ on counter
        [greet-number @counter]])))      ;; notice the @. The prop is an int
```
So, each time the `more-button` is clicked, `counter` will be incremented.

With this setup, answer this question: what rerendering happens each time the `more-button` gets clicked and `counter` gets incremented? 

Don't read on. Test yourself. Spend 30 seconds working it out.

Answer:
  A. `counter` gets incremented (via the `on-click` handler in `more-button`)
  1. Reagent will notice that `counter` is an `input ratom` to `parent-renderer` and it will rerun that renderer. 
  2. Reagent will interpret the hiccup returned by `parent-renderer`, and it will determine that a new (integer) prop has been supplied in the `[greet-number @counter]` part, and it will then rerender that component too. 

Wait. Can that be right? Why doesn't the `[more-button counter]` component rerender too?  After all, its `prop` `counter` has changed?? 

No, I promise it won't rerender. But why not?  Its a bit subtle.

You see, `counter` itself hasn't changed. It is still the same ratom it was before. The value **in** `counter` has been incremented, but `counter` itself is still the same ratom.  So from Reagent's point of view `[more-button counter]` involves the same `prop` as "last time" and it concludes that there's no need for a rerender of that component. 

Had `more-button` dereferenced the `counter` ratom THEN the change in `counter` should have triggered a rerender of `more-button`.  But if you look at `more-button` you'll see no `@counter`. There is no dereference.

If you truly understand this example, then you've gone a long way to officially getting it. 

## Efficient Re-renders

Its only via rerenders that a UI will change.  So re-rendering is pretty essential.  

On the other hand, unnecessary re-rendering should be avoided.  In the worst case, it could lead to performance problems.  

By unnecessary rendering, I mean rerenders which result in unchanged HTML. That's a whole lot of work for no reason.

Whenever the data inputs "change" then it should be rerendered. Which leads us to what "change" means ...

### Lifecycle Functions

When `props` change, the entire underlying React machinery is engaged. React Components can have lifecycle methods like `component-did-update` and these functions will get called, just as they would if you were dealing with a React Component. 

### Lifecycle Functions

Opps. When the rerender is rereun because an input ratom changed, **Lifecycle functions are not run**.  So, for example, `component-did-update` doesn't happen.  

This is different to when `props` trigger a rerender. `prop` changes are more React-like. ratom based changes are more Reagent specific and sidestep the React lifecycle methods.

Careful of this. It trips people up.

## Change Tests

XXX Explain:
  - with props, the tests for "change" involves `=`
  - with ratoms, the tests for change involve `identical?`
