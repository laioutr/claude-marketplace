# Mutations Go Through Orchestr Action Tokens

When one of your Sections, Blocks or data-connected components changes state or calls a backend imperatively (add to cart, submit a form, subscribe, register, save, delete, redeem a code), call it through an **Orchestr action token** with `useActionMutation(Token)`, or with `fetchAction(Token, input)` when you need no mutation state. Never inline the call: no `$fetch` / `useFetch` (not to your own server route either), no direct backend SDK or API call, no hand-built `POST` to `/api/orchestr/action/...`.

Split the work across the layers. The presentational component in `src/runtime/app/components/` emits the intent and takes a `loading` prop. The Section or Block wires that event to `useActionMutation`. The token itself lives in `src/runtime/shared/tokens/`, so your server handler and your frontend import the same value.

## Forbidden

```ts
// ✘ BlockCatalogRequest.vue: the browser talks to the CRM directly
const onSubmit = async (payload: { email: string; postalCode: string }) => {
  await $fetch('https://crm.example.com/api/catalog-requests', { method: 'POST', body: payload });
};
```

## Required

Use a canonical token when one fits. Check the [Canonical Actions](https://docs.laioutr.com/frontend/api-reference/ecommerce/actions) reference first (`@laioutr-core/canonical-types/ecommerce`, `/newsletter`, `/b2b`). Define your own only when nothing fits, and implement an action handler for it on the server:

```ts
// src/runtime/shared/tokens/catalog.ts
import { z } from 'zod/v4';
import { defineActionToken } from '@laioutr-core/core-types/orchestr';

export const CatalogRequestAction = defineActionToken('my-laioutr-app/catalog/request', {
  input: z.object({
    email: z.email(),
    postalCode: z.string(),
  }),
});
```

```vue
<!-- src/runtime/app/blocks/BlockCatalogRequest.vue -->
<script lang="ts">
import { defineBlock, definitionToProps, useActionMutation } from '#imports';
import CatalogRequestForm from '../components/CatalogRequestForm.vue';
import { CatalogRequestAction } from '../../shared/tokens/catalog';

export const definition = defineBlock({
  component: 'BlockCatalogRequest',
  studio: { label: 'Catalog Request' },
  schema: [],
});
</script>

<script setup lang="ts">
defineProps(definitionToProps(definition));

const { mutate: requestCatalog, isPending } = useActionMutation(CatalogRequestAction);
</script>

<template>
  <!-- CatalogRequestForm emits `submit` with { email, postalCode } and renders `loading`; it never calls an action -->
  <CatalogRequestForm :loading="isPending" @submit="requestCatalog" />
</template>
```

`useActionMutation` and `fetchAction` are auto-imports from `#imports`. `useActionMutation` returns `mutate`, `mutateAsync`, `isPending`, `status`, `error`, `data` and `reset` (orchestr 0.100 or later; the older `useMutationAction` is deprecated). Use `mutateAsync` inside a `try` when the Block needs to react to success or failure (a toast, a redirect).

Namespace a custom token with your app's name, as `<your-app>/<feature>/<action>`. The name becomes a URL path, so `defineActionToken` accepts only lower-case letters, digits, `-` and `/`: drop the `@` of a scoped package name.

## After the action: the data on the page

Name the queries that the action makes old in its token. Every page and component that shows one of them then loads it again, and `mutateAsync` resolves when the new data is there. Do not load it again by hand, and do not listen to `orchestr:action:*` hooks for it:

```ts
export const WishlistNoteSaveAction = defineActionToken('my-laioutr-app/wishlist/save-note', {
  invalidates: { entityQueries: [WishlistWithNotesQuery] }, // also `actionQueries: [Token]`
  input: z.object({ itemId: z.string(), note: z.string() }),
});
```

The canonical cart actions name the current cart already. For a target that only one call site knows, pass `invalidates` to `useActionMutation`.

## Show the change at the click

With orchestr 0.104 or later, the page can show the result before the server answers and go back when the action fails:

```ts
const { mutate: updateItems, pendingInputs } = useActionMutation(CartUpdateItemsAction, {
  // One request for quick presses. `mergeCartItemUpdates`: '@laioutr-core/canonical-types/ecommerce'
  collect: { wait: 500, merge: mergeCartItemUpdates },
  optimistic: (changes, layer) =>
    changes.forEach(({ itemId, quantity }) =>
      layer.updateEntity('CartItem', itemId, ({ base }) => ({ base: { ...base, quantity: quantity ?? base.quantity } }))
    ),
});
const isTotalOld = computed(() => pendingInputs.value.length > 0);
```

- Set the value itself (`quantity`), never `count + 1`: an answer can arrive before the change goes, and the count is then wrong for a moment.
- A quantity of 0 removes the line: call `layer.removeEntity('CartItem', itemId)` for it.
- Leave prices and totals to the server, and mark them as loading while `pendingInputs` has an entry.
- Without a named query in `invalidates`, the change disappears when the action answers.
- Do not keep a queue, a debounce or a copy of the list in a `ref` for this. See [Optimistic Changes](https://docs.laioutr.com/frontend/orchestr/optimistic-changes).

## Why

1. **The token is the contract, the handler is swappable.** The Block depends on a token's typed input and output, not on one backend. A project can serve the same token from a different connector without touching your component.
2. **Inline calls skip the pipeline.** `fetchAction` attaches the client environment (market, language, preview) and fires the `orchestr:action:*` runtime hooks. `useActionMutation` adds the `orchestr:action:mutation:*` lifecycle hooks on top. Action middleware and typed errors run on the server. A `$fetch` gets none of this, so other apps listening to those hooks never see your mutation.
3. **Backend credentials stay on the server.** An action handler runs as a server route. A direct SDK or API call from a component runs in the visitor's browser, along with whatever key it needs.
4. **The component stays reusable and testable.** A presentational component that only emits can be rendered in Storybook and reused by another Block. One that calls an action is welded to that action.
5. **A project can protect an action from bots without a code change.** It lists the token in `laioutrrc.json` under `config.botProtection.actions`, with a bot-protection provider app installed. A public form that posts to its own server route has no such switch: bots fill the CRM behind it until someone adds the check on the server and in the client. See [Bot Protection](https://docs.laioutr.com/frontend/features/bot-protection).

## When the token doesn't exist yet

Don't inline a fetch "for now". Without a token there is nothing for a handler to implement. Define the token (input and output as `zod/v4` schemas), write its handler under `src/runtime/server/orchestr/`, then wire it here. See [Orchestr Actions](https://docs.laioutr.com/frontend/orchestr/actions) for tokens, handlers, middleware and error classes, and the [runtime layout](https://docs.laioutr.com/apps/app-development/coding-standards#runtime-layout) for where token files go.

## Related

- [`loading-data-in-components.md`](./loading-data-in-components.md): reading data instead of changing it.
- [`components-render-without-blocking.md`](./components-render-without-blocking.md): an `await` inside a mutation handler is fine. A top-level `await` in setup is not.
- [`tracking-never-degrades-the-page.md`](./tracking-never-degrades-the-page.md): how to report a mutation without letting the report fail it.
- [`three-layer-architecture.md`](../../laioutr-platform/references/three-layer-architecture.md): where presentational components, Sections and Blocks, and tokens live.
- The `designing-action-tokens` skill: designing the token itself — canonical first, naming, input/output schemas, errors.
