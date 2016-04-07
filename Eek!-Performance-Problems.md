
In my experience, performance problems can arise because of either: 

1. `debug` middleware is was being used (and it was doing very deep diffs). Remember to remove it in production using [this technique](https://github.com/Day8/re-frame/blob/be6f49f21e245dea1cd0a857b70dd720bfbe18fd/examples/todomvc/src/todomvc/handlers.cljs#L33) 
2. large and complex objects are being given as props to components

Point 2 can be a problem because `=` is used to compare the previous value in a prop to the new value in a prop, when determining if the component needs rerendering. A [deeper discussion is here](https://github.com/Day8/re-frame/wiki/When-do-components-update%3F). 

If those props are big data structures and differ only in some tiny, leaf aspect, then a lot of CPU cycles will be spend doing the `=` just to eventually work out that there is a difference. 

This problem is exacerbated when components return a lot of hiccup, because lots of hiccup normally means lots of props which, in turn, means lots of `=` work to do on each of the props. Any rerender with those characteristics is going to chew a lot of CPU cycles.

### An Example Of Point 2

Imagine you were rendering a 19 by 19 "Go" board. And imagine that you have a high level board renderer component which creates hiccup for the 361 sub components (19 x 19 grid)  and that it provides to each child a complex object which is the state of the whole  Go board from which the 361 individual grid components are expected to extract what they needed.
  
This arrangement might become slow. You have a parent component returning hiccup for 361 sub-components (a lot of hiccup!).  And for every one of those components, Reagent must check the props to see if they are `=` to last time (in order to see if they themselves need to be rerendered), and that comparison via `=` is deep.  And, because the "Go" board data has actually changed in one place, even after doing the deep `=`, all 361 sub components will have to be rendered because their prop is the entire board and it has changed.

So, when a new stone is placed on the board at one point in the grid, a massive amount of unnecessary calculation is done just to figure out that there's only a change in one place. 

## Solutions 

The solution is to not do the unnecessary work.  

In the Go example, only one point in the Go board actually needs to be rerendered (for each new stone), and yet we asked Reagent to chew a lot of CPU to figure that out. 

Our design would benefit from:
- don't give the big complicated Go board data to each of the 361 sub components and then ask them to extract what they need.  Instead, give each just the part of that data that they need, and nothing more.  That will make the `=` process faster. It will also allow for reagent to figure out that 360 of the sub components have the same data as last time, and don't need rerendering. 
- could you render the board row by row? So that less hiccup is produced by any one component?  Can those rows `subscribe` to just the data for their row, so they only rerender when the row changes; they only generate hiccup when something really has changed?

## Your Ultimate Weapon 

Of course, the way to really track down what is going wrong is to use the [OFFICIAL debugging technique](https://github.com/Day8/re-frame/wiki/Debugging). See the four dominoes play out in the console. You may be surprised by what you find is happening. 



