
My experience is that performance problems arise because either:

1. you are using `debug` middleware and it is doing deep, CPU intensive diffs. Remember to remove `debug` in production using [this technique](https://github.com/Day8/re-frame/blob/be6f49f21e245dea1cd0a857b70dd720bfbe18fd/examples/todomvc/src/todomvc/handlers.cljs#L33) 
2. large and complex objects are being given as props to components

Point 2 can be a problem because Reagent uses `=` to compare the previous value of a prop with the new value of that prop, when determining if the component needs rerendering. A [deeper discussion is here](https://github.com/Day8/re-frame/wiki/When-do-components-update%3F). 

If those props are big data structures which differ only in some tiny, leaf aspect, then a lot of CPU cycles will be spent doing the `=` comparison only to eventually work out that, indeed, the answer is `false`. 

This problem is exacerbated when components return a lot of hiccup, because lots of hiccup normally means lots of props which, in turn, means lots of `=` work to do on each of those props. Any rerender with those characteristics could end up chewing a lot of CPU cycles.

### An Example Of Point 2

Imagine you were rendering a 19 by 19 "Go" board. 

And imagine that you have a high level board renderer component which creates hiccup for the 361 sub components (19 x 19 grid), and that it provides to each child 3 props:


1. The x cord
2. The y coord
3. a large chunk of data representing the current state of the whole Go board, from which each of the 361 individual grid components are expected to extract what they needed to render their grid position. 

This arrangement might become slow. **First**, you have a parent component returning hiccup for 361 sub-components and that's a lot of hiccup!.  **Second**, for every one of those components, Reagent must check the props to see if they are `=` to the value last rendered (in order to see if they need to be rerendered), and that comparison via `=` is deep and expensive for the 3rd prop.  And, **third**, because, after each turn, that 3rd prop will be found to have changed, even after doing the deep and expensive `=`, and so all 361 sub components will have to be rendered, even though the grid position itself will still be rendered the same way as last time in 360 of the cases. 

So, when a new stone is placed on the board at one point in the grid, a massive amount of unnecessary calculation is done just to figure out that there's only a rendering change at one point in the 19x19 grid. 

## Solutions To Point 2

The solution is to not do the unnecessary work.  Duh! 

In the Go example, for each new stone placed, only one point in the Go board actually needs to be rerendered, and yet our code asked Reagent to chew a lot of CPU to figure that out.

Our design would benefit from:
- don't give the big complicated Go board data to each of the 361 sub components and then ask them to extract what they need.  Instead, give each just the part of that data that they need, and nothing more.  That will make the `=` process faster. It will also allow for reagent to figure out that 360 of the sub components have the same data as last time, and don't need rerendering. So only one sub component will itself be rerendered when the parent "board level" component rerenders.
- Also, could you render the board row by row? So that less hiccup is produced by any one component?  Can those rows `subscribe` to just the data for their row, so they only rerender when the row changes; they only generate hiccup when something really has changed?

## Your Ultimate Weapon 

Of course, the way to really track down what is going on is to use the [OFFICIAL debugging technique](https://github.com/Day8/re-frame/wiki/Debugging). See the four dominoes play out in the console. You may be surprised by what you find is happening. 



