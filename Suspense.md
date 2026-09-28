`<Suspense>` lets you display a fallback UI (like a loading indicator or skeleton) while its child components are waiting for an asynchronous operation to complete (such as lazy-loading code or fetching data).

> **Note:** Works seamlessly with `React.lazy()` for code-splitting and the `use` hook for inline promise resolution.

```jsx
import { lazy, Suspense, use } from 'react';

// Scenario A: Lazy load a component on demand
const HeavyComponent = lazy(() => import('./HeavyComponent'));
const Page = () => {
    return (
        <Suspense fallback={<div>Loading...</div>}>
            <HeavyComponent />
        </Suspense>
    );
};

// Scenario B: Suspend rendering until 'dataPromise' resolves
const Chart = ({ dataPromise }) => {
    const data = use(dataPromise);
    return <div className="chart">{data.title}</div>;
};
const Container = ({ dataPromise }) => {
    return (
        <Suspense fallback={<div>Loading...</div>}>
            <Chart dataPromise={dataPromise} />
        </Suspense>
    );
};
```