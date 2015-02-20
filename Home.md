***

Yet to write:
  - when and why do components update ?
  - Using () instead of [ ]





Features:

1. Nearly all the functions you write are pure, so the computational pieces of your app can
   be described, understood and tested independently.
2. Composition of these computational parts happens via reactive data flows - a dynamic,
   unidirectional Signal graph.
3. The resulting architecture involves "derived data" flowing in a two-stage, reactive loop (cycle),
   through pure functions.  To put it another way, time is explicitly modeled.
4. The jarring thing about re-frame is how simple it all is. Beautifully simple! Our reference
   implementation is little more than 100 lines of code.
5. But it scales up so nicely to more complex apps.  Frameworks are just pesky overhead at small
   scale - its how they help you to tame complexity that defines them.
7. Re-frame is impressively buzzword compliant: it has FRP-nature,
   unidirectional data flow, pristinely pure functions, conveyor belts, statechart-friendliness (FSM)
   and claims an immaculate hammock conception.
   It also has a charming xkcd reference (soon)
   and a hilarious, insiders-joke T-shirt, ideal for conferences (in design).