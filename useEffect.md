Synchronizes a component with an external system (e.g., browser APIs, networks, timers). It runs asynchronously **after the component has rendered** to the screen.

```jsx
import { useEffect } from 'react';

const Component = () => {
    // Runs on every render
    useEffect(() => {
        console.log('Component rendered or updated');
    });

    // Runs only once on mount
    useEffect(() => {
        fetch('/api').then(...);
    }, []);

    // Runs on mount and when dependencies change
    useEffect(() => {
        fetch('/api').then(...);
    }, [dep1, dep2, ...]);

    // Returns a cleanup function
    useEffect(() => {
        const socket = ...
        return () => socket.close();
    }, []);
}
```

This table maps traditional Class Component lifecycle methods to their modern Functional Component equivalents using useEffect (and React.memo for update checks).

|Class Component|Functional Component|
|---|---|
|`componentDidMount`|`useEffect(() => { ... }, [])`|
|`componentDidUpdate`|`useEffect(() => { ... }, [dep1, dep2])`|
|`componentWillUnmount`|`useEffect(() => { return () => { ... } }, [])`|
|`shouldComponentUpdate`|`React.memo(Component, arePropsEqual)`|