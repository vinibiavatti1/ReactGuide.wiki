Passes a promise or context resource directly inside render. It integrates with `<Suspense>` to suspend component rendering until promises resolve, and unlike standard Hooks, it can be called conditionally (inside `if` statements) and within loops.

```jsx
import { use } from 'react';

// Scenario A: Reading a promise (suspends component until resolved)
const Component1 = ({ commentsPromise }) => {
    const comments = use(commentsPromise);
};

// Scenario B: Reading context
const Component2 = () => {
    const theme = use(ThemeContext);
};

// Allowed inside conditional blocks or loops
const Component3 = ({ commentsPromise }) => {
    if (commentsPromise) {
        const comments = use(commentsPromise);
    }
};
```