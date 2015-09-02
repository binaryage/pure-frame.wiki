**This page is a work in progress ... don't waste your time reading it just yet**

In this intermediate Reagent tutorial, we answer the question: when do Components render and why?  

## Being Reactive

Reagent Components are "reactive" in the following way:
  - each component has a render function 
  - a render function turns `input data` into `hiccup`  (HTML)
  - render functions are **rerun** when their `input data` changes, producing new hiccup

It is the whole re-running thing which makes the Component reactive. 

When its input change, it re-runs. It reacts to changes in its inputs, producing a new output. 

## The Two Inputs

Okay, so, what are these `inputs`?  What are the things which, when they change, cause the renderer to be rerun?

Well, it turns out there are two kinds of `input data`: 
  - `props`
  - `ratoms`.  

As we'll soon see, these two kinds of input are not quite equal.

## Efficient Re-renders

Its only via rerenders that a UI will change.  So re-rendering is pretty essential.  

On the other hand, unnecessary re-rendering should be avoided.  In the worst case, it could lead to performance problems.  

By unnecessary rendering, I mean rerenders which result in unchanged HTML. 

## The Inputs

Consider this Component:
```clj
(defn greet
   [name]          ;; name is a string            
   [:div "Hello " name])
```

React calls `name` a `prop` (short for property).  In Reagent, it looks more like a parameter to the renderer. 

When the value of `name` changes, `greet` will rerender.  Think about that for a minute. Go back and reread that last sentence. How can the value of `name` change? 

Imagine we had a parent Component, using `greet`
```
(defn greet-family
   [] 
   [:div 
      [greet "Dad"]
      [greet (str "Mum" (rand-int 1000))]])
```

There's three components there:  a `:div` component, with two children.  The 1st of the children, will always be given the `name` "Dad".  But the 2nd child will tend to have a different value for `name` each time that `greet-family` renders. 

Which means we can now answer the question posed above - how can the value of `name` change for a `greet` component?  Answer: when the parent Component re-renders, and supplies a new value as the `prop`.  

So props might change when the parent rerenders a child.  The parent might supply a new "parameter" **value**. 





