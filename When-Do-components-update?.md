> **This page is incomplete ... still being slowly edited**

In this intermediate Reagent tutorial, we answer the question: when do Components render and why?  

## Being Reactive

Reagent Components are "reactive" in the following way:
  - each Component has a render function 
  - a render function turns `input data` into `hiccup`  (HTML)
  - render functions are **rerun** when their `input data` changes, producing new hiccup

It is this whole **re-running** thing which makes the Component reactive. It "reacts" to changes in its inputs, producing a new output. 

## The Two Inputs

So, what are these `inputs`?  What are the things which, when they change, cause the renderer to be rerun?

Well, it turns out there are two kinds of `input data`: 
  - `props`
  - `ratoms`  

As we'll soon see, these two kinds of input are not quite equal. There are subtle differences.

## Props

Let's explore the first of these `inputs`. 

Consider this Component:
```clj
(defn greet
   [name]          ;; name is a string            
   [:div "Hello " name])
```

React calls `name` a `prop` (short for property). In the case above, it is a string value.  In our clojurescript/Reagent world, it takes the form of a parameter to the renderer. 

Each time the value of `name` changes over time, `greet` will rerender. Wait, what? How exactly can the value of `name` change over time - isn't it just a parameter? Don't parameters only ever get one value, when the function is called?

Well ... remember that `greet` is going to be `promoted` to be the render function of a Component. As a Component renderer, it will get called at least once, but perhaps many, many times. 

To understand, imagine we had a parent Component, which uses `greet`:
```
(defn greet-family
   [] 
   [:div 
      [greet "Dad"]
      [greet (str "Bro-" (rand-int 1000))]])
```

When the hiccup returned by `greet-family` is interpreted, Reagent will create 3 further components:  

  - a `:div` component, with two children.  
  - the 1st child will always be given the `name` "Dad". Always. 
  - the 2nd child will likely have a different value for `name` each time that `greet-family` renders. Perhaps "Bro-43" one time and "Bro-478" the next. Only 1 time in a 1000 will it be the same as last time. 

Each time Reagent is interpreting the hiccup output of a `greet-family` Component,  it will check to see if the 3 rerendered Components themselves need rerendering.  The test reagent uses is a simple one: in each case, have the `props` supplied changed? 

If the props are different, then that Component's render will be called to create new hiccup.  But if the `props` to that component are the same, then no need to rerender it. 

Obviously `[greet "Dad"]` component will get the same `props` and not need re-rendering.  It will render once, at the beginning, but never again, no matter how many times `greet-family` itself was rerendered. 

On the other hand, `[greet (str "Bro-" (rand-int 1000))]` will almost always get a different `name` prop. If `greet-family` rerenders, then that component will pretty much always re-render too ... although about 1 time in a 1000 the prop this time will be the same as last time, and it won't need to be rerendered.

Which means we can now answer the question posed above - how can the value of `name` change over time for a given `greet` component?  Answer: when the parent Component re-renders, and supplies a new value as the `prop`.  

`props` flow from the parent. A component can't get new props unless its parent rerenders. 

## Lifecycle Functions

When `props` change, the entire underlying React machinery is engaged. React Components can have lifecycle methods like `component-did-update` and these functions will get called, just as they would if you were dealing with a React Component. 

## Ratoms

Let's now discuss the 2nd form of `data input` via a contrived example ...

```clj
(def name  (reagent.ratom/atom "You"))

(defn greet-ratom
   []           ;; <--- no props     
   [:div "Hello " @name])   ;; notice that @
```

`greet-ratom` is going to return the hiccup  `[:div "Hello " "You"]`

Well, initially anyway, because `name` contains the value "You".

Data is flowing into the render function via this `name` ratom.  Reagent will detect that this renderer (Component) has an input which is a ratom, and it will watch that ratom for changes. 

So what happens if I were to `(reset! name "undead")`?  Well, Reagent would detect that change in `name`, and it will rerun any Component renderer which is dependent upon it.  That means `greet-ratom` is rerun, producing the new hiccup `[:div "Hello " "undead"]`.

Just so we're clear: a "data input" changes (the value in a ratom) and the renderer is rerun to produce new hiccup.  The Component is reactive. 

## Lifecycle Functions

Opps. When the rerender is rereun because an input ratom changed, Lifecycle functions are not run.  So `component-did-update` doesn't happen.  

So this is different to when `props` trigger a rerender. `prop` changes are more React-like. ratom based changes are more Reagent specific, sidestepping the React lifecycle methods.

Careful of this. It trips people up.

## Advanced

Let's take things one step further ...

```clj
(defn greet-ratom
   [name]           ;; a prop - a ratom 
   [:div "Hello " @name])   ;; notice that @
```

Now we have an interesting combination.  We are passing in a ratom as a prop. 

XXX  When reagent tests to see if the prop has changed, it will find it has not.  Because the ratom will always test equal to itself  (the value in the ratom doesn't come into it). 

XXX BUT 


## Efficient Re-renders

Its only via rerenders that a UI will change.  So re-rendering is pretty essential.  

On the other hand, unnecessary re-rendering should be avoided.  In the worst case, it could lead to performance problems.  

By unnecessary rendering, I mean rerenders which result in unchanged HTML. That's a whole lot of work for no reason.

Whenever the data inputs "change" then it should be rerendered. Which leads us to what "change" means ...

## Change Tests

XXX with props, the tests for "change" involve `=`
XXX with ratoms, the tests for change involve `identical?`
