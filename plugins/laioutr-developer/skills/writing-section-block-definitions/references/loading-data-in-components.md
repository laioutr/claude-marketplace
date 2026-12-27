# A Component Loads Its Own Data with a Composable of Orchestr

When a Section, a Block or a component needs data that its `query` field does not give it, read it with an Orchestr composable. Use `useEntityQuery` for entities and `useActionQuery` for the answer of an action. Never keep a copy in a `ref` that you fill in `onMounted`, and never fetch it again by hand after a mutation.

| You need | Use | Since |
| --- | --- | --- |
| Data an editor picks in Studio | a `query` field ([`consuming-query-fields.md`](./consuming-query-fields.md)) | |
| Entities whose query the component decides (the cart, related posts) | `useEntityQuery(query, { loading?, staleTime? })` | orchestr 0.100 |
| The answer of an action that only reads (the current customer, free time slots) | `useActionQuery(Token, input, { enabled?, loading?, staleTime? })` | orchestr 0.100 |
| A query in a route middleware, a plugin or an event handler | `await fetchEntityQuery(query)` | orchestr 0.100 |
| An entity that some query already loaded | `useEntityCache()`: `get`, `bySlug`, `linkedIds` | orchestr 0.102 |
| The product, category or post the page is about | `usePageSubject('Product')` | core 0.104 |
| Paging, load more, and why a list is empty | `useEntityQueryControls(() => props.products)` | orchestr 0.102 (`emptyCase`: 0.103) |
| A URL with another page, sorting or filter | `entityQueryUrl(set, changes)` | orchestr 0.102 |
| Data to load again after something other than an action changed it | `invalidateEntityQueries({ token })`, `invalidateActionQueries({ token })` | orchestr 0.100 |

All of them are auto-imports from `#imports`. Check the installed version of `@laioutr-core/orchestr` before you use one: on an older core it does not exist.

The examples use the names of core 0.105. On core 0.100 to 0.104, write `result` in place of `data` for `useEntityQuery`, `server: false` in place of `loading: 'deferred'`, and `QueryWireRequestQuery` in place of `EntityQueryInput`.

```ts
// ✘ a copy that goes stale, a fetch by hand, and deprecated calls
const cart = ref();
const store = useOrchestrStore();
const refresh = async () => {
  store.invalidateQuery('cart');
  await store.executeQueries([cartQuery]);
  const read = store.getClientQueryResult(cartQuery);
  if (read.status === 'ok') cart.value = read.entities[0];
};
onMounted(refresh);

// ✅ one line of state, always the current cart
const { data, error } = useEntityQuery(cartQuery, { loading: 'deferred' });
const cart = computed(() => data.value?.entities[0]);
```

The cart actions name the cart query in their token (`invalidates`), so the second version also shows the new cart after an add to cart, with no code for it.

## The query object

A query names its token in `queryName`, the entity components it needs, and one entry for each link, keyed by the token of the link:

```ts
import { CartItemsLink, GetCurrentCartQuery } from '@laioutr-core/canonical-types/ecommerce';
import { CartBase, CartCost } from '@laioutr-core/canonical-types/entity/cart';
import { CartItemBase } from '@laioutr-core/canonical-types/entity/cart-item';
import { unwrapToken } from '@laioutr-core/core-types/orchestr';
import type { EntityQueryInput } from '#orchestr/types';

const cartQuery = {
  id: 'my-laioutr-app:mini-cart', // a name for this use of the query, unique in your app
  queryName: GetCurrentCartQuery,
  components: [CartBase, CartCost],
  links: { [unwrapToken(CartItemsLink)]: { components: [CartItemBase] } },
} satisfies EntityQueryInput;

const { data, error } = useEntityQuery(cartQuery, { loading: 'deferred' });
const cart = computed(() => data.value?.entities[0]);
// The canonical cart also has a line for each discount code.
const lines = computed(() =>
  (cart.value?.links['ecommerce/cart/cart-items'].entities ?? []).filter(({ components }) => components.base.type === 'product')
);
```

- A query with an input takes `arguments: { … }`. A list takes `pagination: { offset: 0, limit: 12 }`, and so does a link.
- `satisfies EntityQueryInput` keeps the exact type, so `components` and `links` of the result have their types.
- For a query that depends on props, pass a `computed`.
- A visitor without a cart gives the `status` `absent` (`success` before core 0.105), `error` `undefined` and no entity. That is an empty cart, not a failure.

## Rules

1. **Data of one visitor gets `loading: 'deferred'`.** The server render puts every answer into the HTML, and a shared cache can store that HTML. A cart, a customer or an address rendered on the server can reach another visitor.
2. **Do not `await` these composables.** They return refs that fill in. See [`components-render-without-blocking.md`](./components-render-without-blocking.md).
3. **Pass a getter for an input that changes**, such as `() => ({ month: month.value })`. The composable then loads again by itself. Return `undefined` from the getter of `useEntityQuery`, or set `enabled` of `useActionQuery`, while there is nothing to load.
4. **Show an error as an error.** A query that fails as a whole can read as an empty set, so check `error` or `status` before you render "nothing found".
5. **Do not write to a result.** It is frozen, and every reader shares it. Copy a list before you sort it.

## Deprecated names

These still work and must not appear in new code. Replace them when you touch the file:

| Deprecated | Use |
| --- | --- |
| `useQueryAction`, `useFetchAction` | `useActionQuery` |
| `useMutationAction` | `useActionMutation` (`isLoading` is `isPending`) |
| `useOrchestrStore` | `useEntityQuery`, `fetchEntityQuery` or `useEntityCache` |
| `useOrchestrEntities` | `useEntityCache` |
| `useOrchestrQueryState` | `useEntityQueryControls` |
| `buildQueryUrl`, `navigateQuery` | `entityQueryUrl` |
| `invalidateOrchestrQueries` | `invalidateEntityQueries`, `invalidateActionQueries` |
| `result` of `useEntityQuery`, `server: false` (since core 0.105) | `data`, `loading: 'deferred'` |

Pinia and Pinia Colada are not part of the platform since core 0.101. An app that needs a store of its own installs Pinia itself.

## Why

1. **One answer for every reader.** Components with an equal query share one request and one result. A copy in a `ref` misses every later change.
2. **The store keeps data fresh.** It loads a stale answer again when the visitor returns to the tab, and it loads what an action changed. Code that refreshes by hand usually loads the same data twice.
3. **Two calls that look alike differ.** `invalidateEntityQueries` keeps the old values on the page until the new ones arrive. The deprecated `invalidateQuery` removes them, so the component flickers to empty.

## Related

- [Client Store](https://docs.laioutr.com/frontend/orchestr/client-store) and [Freshness](https://docs.laioutr.com/frontend/orchestr/freshness) in the docs.
- [`mutations-use-action-tokens.md`](./mutations-use-action-tokens.md): calling an action that changes something.
