# A Page Opens With What the Browser Has: Mark What It Does Not Wait For

Since core 0.105, a click on a link opens the new page as soon as a section has all the data it waits for, for example the name and the price that a product tile loaded. The page shows from the top down to the first section or block that still waits. One heavy component at the top therefore holds back everything below it.

Mark each part of a `query` field that the section can render without:

```ts
{
  type: 'query',
  name: 'product',
  label: 'Product',
  entityType: 'Product',
  singleEntity: true,
  components: [ProductBase, ProductInfo, { token: ProductRating, loading: 'non-blocking' }],
  links: {
    'ecommerce/product/variants': {
      entityType: 'ProductVariant',
      components: [ProductVariantBase],
      loading: 'non-blocking',
    },
  },
}
```

Without a mark, the page waits (`'blocking'`). The server render has every value in both cases, so the mark changes nothing for search engines or a first visit.

## Read a marked part

A marked component or link can be `undefined`. Its state is on the entity, under the same name:

```ts
const rating = computed(() => props.product?.components.rating);
const isOnTheWay = computed(() => props.product?.states.rating.status === 'pending');
```

`status` is `pending`, `success`, `absent` (the server answered, there is no value) or `error`. Read the value first and the status only when there is no value. Give the placeholder the height of the finished content.

`loading: 'non-blocking'` on the query field itself turns the prop into such a state:

```ts
const items = computed(() => props.query?.data?.entities ?? []);
```

Use it for a section above the main content, such as breadcrumbs.

## Rules

1. **Request each component that you read.** A block that relies on the `components` of the block above it can now render before they are there.
2. **Read props in the template or in a `computed`, never once in `setup`.** The answer of the server replaces what a tile gave. Pass a getter (`() => props.product`) to a function that keeps following the product.
3. **Mark a part only when the section looks right without it.** A price block without a price is worse than a price block that comes 200 ms later.
4. **Hold an analytics event until its data is there.** A `ViewItem` without a SKU counts as a view of a different product.
5. **A plugin on `page:finish` can run before the answer.** Follow `usePageSubject()` in its place.

## Name the entities of your own query

The browser does not know which entity a query will answer with. `@laioutr-app/ui` says it for `ProductBySlugQuery`. For a query of your own that a list can prepare, add a handler in a client plugin:

```ts
export default defineNuxtPlugin(() => {
  defineClientQueryHandler(StoreBySlugQuery, ({ input, cache }) => {
    const store = cache.bySlug('Store', input.slug);
    return store ? [store.id] : 'defer';
  });
});
```

`'defer'` makes the page wait. The server still answers the query, and its answer wins.

## Why

1. **The visitor sees the page at the click.** Without a mark, the page of a known product waits for its media, its variants and its rating before it shows the name.
2. **A missing value has a reason.** `undefined` alone cannot tell "on the way" from "this product has no rating", and the two need a different template.
3. **Nothing moves.** The page never shows a part below a gap, so a late answer does not push away what the visitor reads.

## Related

- [Loading States](https://docs.laioutr.com/apps/app-development/loading-states) in the docs.
- [`consuming-query-fields.md`](./consuming-query-fields.md): filters, sorting and pagination of the prop.
- [`loading-data-in-components.md`](./loading-data-in-components.md): data that no `query` field gives. The composables use the same words.
