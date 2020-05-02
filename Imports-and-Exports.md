As discussed in [File Structure](https://github.com/ud-cs-social-good/ud-cs-social-good.github.io/wiki/File-Structure)
all components and views are export in the `index.tsx` files in their
respective directories in the following way:

```tsx
export { Component1 } from './Component1/Component1';
export { Component2 } from './Component2/Component2';
export { Component3 } from './Component3/Component3';
// ...
```

The reason why we do this is to make imports later on easier.
By export all components and views we are now able to import any components we
need from the `component/` directory without having to specify its
subdirectory. This means that instead of importing `Component1` like this:
```tsx
import { Component1 } from 'components/Component1';
```
We can now say:
```tsx
import { Component1 } from 'components';
```

Furthermore, we can now import multiple components in one statement. Instead of
importing `Component1`, `Component2`, and `Component3` like this:
```tsx
import { Component1 } from 'components/Component1';
import { Component2 } from 'components/Component2';
import { Component3 } from 'components/Component3';
```
We can now say:
```tsx
import {
    Component1,
    Component2,
    Component3,
} from 'components';
```

This make our code less verbose, easier to read and more maintainable, as we no
longer need to worry about paths to components in our import statements.

We also have fewer import statements to refactor if we decide to rename a
component, as we would only have change the component name we import, not it's
file path.

> **Note:**  we are able to import components and view from anywhere in our
> project using absolute paths as opposed to relative paths because this
> application enables absolute paths rooted at the `src/` directory.
