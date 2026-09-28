Caches the result of a calculation between renders. It will only recompute the memoized value when one of the dependencies has changed.

> **Note:** For **lightweight operations**, simply compute the value directly in the function component.

```jsx
import { useMemo } from 'react';

const Component = () => {
    // Lightweight operation (performed for every render)
    const sortedProducts1 = lightSort(products);

    // Heavy operation (performed only when dependencies change)
    const sortedProducts2 = useMemo(() => heavySort(products), [products]);
};
```