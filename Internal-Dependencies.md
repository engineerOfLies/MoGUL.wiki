Here is how the internal libraries of MoGUL depend on each other:
[[images/dependency-chart.jpg]]
Note how the libraries at the top are not dependent on much.  They can easily be cherry-picked out of MoGUL to be included in other projects that do no need the game engine support libraries.
NOTE: The arrow denotes the relationship {Is required}-->{by this component}