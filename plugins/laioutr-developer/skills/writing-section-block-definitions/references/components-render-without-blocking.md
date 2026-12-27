# A Section or Block Never Awaits in Setup

Never put a top-level `await` in the `<script setup>` of a Section, a Block, or any component of yours that loads its own data. Start the request, render the empty state immediately, and fill in when the data lands.

A top-level `await` compiles to an async `setup()`. Vue suspends the component, and Nuxt's root Suspense stays unresolved until that promise settles, so nothing on the page becomes interactive until your component's data arrives. A Section in a header or footer pays that cost on every route.

```ts
// ✘ the whole page waits for the visitor's addresses
if (import.meta.client) {
  const { addresses: loaded } = await fetchAction(AddressGetAllAction);
  addresses.value = loaded;
}

// ✅ the request starts after the hydration, the section renders now
const { data, error } = useActionQuery(AddressGetAllAction, undefined, { loading: 'deferred' });
const addresses = computed(() => data.value?.addresses ?? []);
```

`useActionQuery` is an auto-import from `#imports` (orchestr 0.100 or later); `AddressGetAllAction` comes from `@laioutr-core/canonical-types/ecommerce`. `loading: 'deferred'` (before core 0.105: `server: false`) keeps the visitor's addresses out of the HTML that a shared cache can store.

Three obligations come with it:

- **Derive everything from the refs of the composable.** `data` is `undefined` until the answer lands.
- **Keep the template safe for that starting value.** Computeds return `[]` / `undefined`, and the props you pass down are optional. A component that needs a `v-if` around its whole template to survive the empty state never had its empty state designed.
- **Handle the failure.** `useActionQuery` and `useEntityQuery` never throw: read `error`. When you call `fetchAction` yourself, add a `.catch`. Without it, the failure becomes an unhandled rejection, and the component keeps stale contents.

## Composables that return refs

`useEntityQuery` and `useActionQuery` return refs that fill in and never suspend the component. Call them without `await`. For a request that follows a reactive input, pass a getter:

```ts
// OrderGetStatisticsAction from '@laioutr-core/canonical-types/ecommerce'
const year = ref(new Date().getFullYear());

const { data, isFetching } = useActionQuery(OrderGetStatisticsAction, () => ({ year: year.value }), { loading: 'deferred' });
const months = computed(() => data.value?.months ?? []);
```

While the next year loads, `data` keeps the answer shown last. [`loading-data-in-components.md`](./loading-data-in-components.md) says which composable fits which data.

## Loading a heavy component

Split it with `defineAsyncComponent(() => import('../components/HeavyMap.vue'))`, or use the `Lazy` prefix on a component Nuxt registers. Either suspends only that subtree. Never `await import(...)` at the top level of setup, because that suspends the importer.

## Why

1. **One slow component holds the whole page.** The root Suspense waits for every async `setup()` beneath it. Your Section shares that boundary with every other Section on the page, so its round trip becomes the page's time to interactive.
2. **Chrome multiplies the cost.** A header, footer or flyout Section renders on every route, so an `await` there is paid on every navigation, not once.
3. **The empty state is part of the contract.** Data can be slow, missing, or fail. A component that renders without it degrades to empty instead of blocking the page.
4. **A swallowed rejection is invisible.** Without a look at `error`, a failed load leaves old data on screen and no trace in the console.

## When this doesn't apply

An `await` is fine wherever it does not run during setup: an event handler, a `watch` callback, `onMounted`, or a mutation's `mutateAsync`. Those are the normal case, and nothing here restricts them.

## How to check

The Vue SFC compiler decides. A component is async when its compiled output contains `_withAsyncContext`. In practice, grepping `<script setup>` for a top-level `await` finds the same thing.

## Related

- [`mutations-use-action-tokens.md`](./mutations-use-action-tokens.md): the `await` inside a mutation handler belongs there, not in setup.
- [`tracking-never-degrades-the-page.md`](./tracking-never-degrades-the-page.md): the same "the page wins" stance, applied to analytics.
