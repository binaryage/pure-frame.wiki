**This page is a work in progress ... don't waste your time reading it just yet**

In this intermediate Reagent tutorial, we answer the question: when do Components render and why?  

## Being Reactive

Reagent Components are "reactive" in the following way:
  - each component has a render function 
  - a render function turns `input data` into `hiccup`  (HTML)
  - render functions are **rerun** when their `input data` changes, producing new hiccup

It is the whole re-running thing which makes the Component reactive. 

When its input change, it re-runs. It reacts to changes in its inputs, producing a new output. 

## The Inputs

Okay, so, what are these `inputs`?  What are the things which, when they change, cause the renderer to rerun?

Well, it turns out there are two kinds of `input data`: 
  - `props`
  - `ratoms`.  A

s we'll soon see, these two kinds of input are not quite equal.

## Efficient Re-renders

Its only via rerenders that a given UI will change.  So re-rendering is pretty essential.  

On the other hand, unnecessary re-rendering should be avoided.  In the worst case, it could lead to performance problems.  

By unnecessary rendering, I mean rerenders which result in unchanged HTML. That's a waste of time. Nothing changes.

## The Inputs

Consider this Component:
```clj
(defn greet
   [name]          ;;             
   [:div "Hello " name])
```

React calls `name` a `prop` (short for property).  In Reagent, it looks more like a parameter to the renderer. 

When he value of `name` changes, then `greet` will rerender.  Think about that for a minute. Go back and reread that last sentence. How can the value of `name` change? 

Imagine we had a parent Component, using `greet`
```
(defn greet-family
   [] 
   [:div 
      [greet "Dad"]
      [greet "Mum"]])
```


