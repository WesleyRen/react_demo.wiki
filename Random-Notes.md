# Random Notes
Welcome to the react_demo wiki!

For basic setup steps for this repo, please check README.

This is more of random notes for React JS

## Arrow function vs named function
-- An abbreviated version of this: https://frontarm.com/james-k-nelson/when-to-use-arrow-functions/
### Pros
1. Arrows prevent this bugs

### Cons
1. Function definition is… usually not that expensive, unless when it is.
Each time your browser executes a => statement, it needs to create a new function object. And this can be an expensive operation, depending on the circumstances.
2. Two functions are never equal to each other

### Other notes
Defining arrows once
If performance is important for your component, you’ll want to define any arrow functions just once. And the obvious time to do this is when the component loads.

One way of accomplishing this would be to define all your arrow functions in the constructor. Of course, this would become unwieldy for any reasonably complex component, and wouldn’t really have any benefit over simply using Function.prototype.bind.

### Rules of thumb:
1. If your environment supports arrow methods, you can use them for all methods.

2. Use arrow functions within render. It’s ok. I promise.

3. If performance becomes an issue, check whether arrow functions are causing PureComponent or shouldComponentUpdate to make unnecessary updates.