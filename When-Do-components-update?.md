**This page is a work in progress ... don't waste your time reading it just yet**


In this intermediate Reagent tutorial, we answer the question: when do Components render and why?  

## Being Reactive

Reagent Components are "recative" in the following way:
  - Central to any Reagent component is a render function 
  - Renderers turn `input data` into `hiccup`  (HTML)
  - Renderers are rerun automagically when any of their `input data` changes, producing new hiccup
  - There's two kinds of `input data`: `props` and `ratoms`
  - These two kinds on input are not quite equal

To explain the process anther way: when the "input" data flowing into a Component changes, they "react" by rerendering that data, and producing new HTML. 

Its only via rerenders that a given UI will change.  So rerendering is essential.  On the ohter hand, unnecessary rerendering should be avoided.  In the worst case, it could lead to performance problems.  By unnecessary rendering, we mean rerenders which result in unchanged HTML.  

## The Two Triggers 

A Component will rerender if either:
   1. The Component props change (aka parameters to a render function in Reagent)
   2. a reagent/atom (aka ratom) derefed within the render changes
  



```clj

```



