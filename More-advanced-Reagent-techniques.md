Of Interest:

  - A technique for forcing component re-creation <br>
    https://groups.google.com/forum/#!topic/reagent-project/tNY4gzk7TUY

  - Getting access to "props" (latest renderer params) in lifecycle functions <br>
    http://nils-blum-oeste.net/clojurescripts-reagent-using-props-in-lifecycle-hooks/

  - CSS Animation using React's CSSTransitionGroup <br>
    http://www.mattgreer.org/articles/a-game-made-with-reagent/

  - Can Reagent components work with html canvas? 
    https://www.reddit.com/r/Clojure/comments/3cq5hg/can_reagent_components_work_with_html_canvas/


FAQ:

## I can't seem to use an entity like "nbsp"

Require in goog strings...

``
(:require [goog.string :as gstring])
``
Then do this...

```
[:span (gstring/unescapeEntities "&nbsp;")]
```

