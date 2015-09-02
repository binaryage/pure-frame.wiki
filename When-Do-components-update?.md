**This page is a work in progress ... don't waste your time reading it just yet**

In this intermediate Reagent tutorial, we answer the question: when do Components render and why?  

## Being Reactive

Reagent Components are "reactive" in the following way:
  - each component has a render function 
  - a render function turns `input data` into `hiccup`  (HTML)
  - render functions are **rerun** when their `input data` changes, producing new hiccup

It is this whole **re-running** thing which makes the Component reactive. It "reacts" to changes in its inputs, producing a new output. 

## The Two Inputs

Okay, so, what are these `inputs`?  What are the things which, when they change, cause the renderer to be rerun?

Well, it turns out there are two kinds of `input data`: 
  - `props`
  - `ratoms`  

As we'll soon see, these two kinds of input are not quite equal. There are subtle differences.

## Efficient Re-renders

Its only via rerenders that a UI will change.  So re-rendering is pretty essential.  

On the other hand, unnecessary re-rendering should be avoided.  In the worst case, it could lead to performance problems.  

By unnecessary rendering, I mean rerenders which result in unchanged HTML. That's a whole lot of work for no reason.

## Props

Let's explore the first of the `inputs`. 

Consider this Component:
```clj
(defn greet
   [name]          ;; name is a string            
   [:div "Hello " name])
```

React calls `name` a `prop` (short for property). In the case above, it is a string value.  In our clojurescript/Reagent world, it takes the form of a parameter to the renderer. 

Each time the value of `name` changes over time, `greet` will rerender. Wait. Think about that for a minute. Go back and reread that last sentence. How exactly can the value of `name` change over time - isn't it just a parameter? Don't parameters only ever get one value, when the function is called?

Hmm. Remember that `greet` is going to be `promoted` to be the render function of an Component. As a Component renderer, it is a function which will get called at least once, but perhaps many, many times. 

To understand, imagine we had a parent Component, which uses `greet`:
```
(defn greet-family
   [] 
   [:div 
      [greet "Dad"]
      [greet (str "Bro-" (rand-int 1000))]])
```

When that returned hiccup is interpreted, Reagent will create 3 further components:  a `:div` component, with two children.  The 1st of the children will always be given the `name` "Dad". Always. But the 2nd child will likely have a different value for `name` each time that `greet-family` renders. Perhaps "Bro-43" one time and "Bro-478" the next. Only one time in a 1000 will it be the same as last time. 

Each time Reagent is interpreting the hiccup output of a `greet-family` Component,  it will check to see if the 3 rerendered Components themselves need rerendering.  The test reagent uses is a simple one: have the `props` supplied to the 3 Components changed?  

If the props are different, then that Component's render will be called to create new hiccup.  If the `props` to that component are the same, then no need to rerender it. 

Obviously `[greet "Dad"]` component will get the same `props` and never change.  It will render once, at the beginning, but never again, no matter how many times `greet-family` itself was rerendered. 

On the other hand, `[greet (str "Bro-" (rand-int 1000))]` will almost always get a different `name` prop. If `greet-family` rerenders, then that component will pretty much always re-render ... although about 1 time in a 1000, it won't need to. 

Which means we can now answer the question posed above - how can the value of `name` change for a `greet` component?  Answer: when the parent Component re-renders, and supplies a new value as the `prop`.  

## Lifecycle Functions

Reagent Components can have lifecycle functions like `component-did-update`.  XXX React. 

When `props` change and the renderer gets rerun, then all the appropriate lifecycle functions are run.  

## Ratoms

So props might change when the parent rerenders a child.  The parent might supply a new "parameter" **value**. 




