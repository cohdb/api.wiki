This is a proposal for an API refactor and a cursor pagination implementation.

# API Refactor

## The Problem
Right now, filters have to be explicitly defined. That means they have to be written, tested, and included in controllers manually. This makes filtering behaviour inconsistent from the perspective of an API user because not all returned attributes of a model can be filtered on, and some filters expect input that doesn't correspond one-to-one with model attributes.

## The Solution
Move controllers to a generic API framework consisting of the following elements per action type:

### `index`
- `policy_scope(Model)` to set the initial scope.
- `filter(params)` that accepts and filters on `permitted_attributes`. If a `cursor` param is present, it will be decoded and used to filter. If a `cursor` param is present along with other permitted attributes, a `400` bad request respond will be returned.
- `order_by(params)` that orders the response set as instructed.
- `page(params)` that handles limiting and paging if a `cursor` param is passed.

### `show`
- `policy_scope(Model)` to set the initial scope.
- `find(params[:id])` to pull the requested entry.

### `update`
TBD

### `create`
TBD

In addition, each action should accept an `include` param that takes a comma-separated list of associations, for example `include=players,user`, and returns the appropriate associated entities for each item in the response. There also needs to be a way to return `meta` in a response, and ideally some way to specify which attributes on response items that will be serialized and returned.

# Cursor Pagination

## The Problem
There needs to be a way to robustly handle paging in order to facilitate infinite scroll, without using offsets.

## The Solution
Every `index` action will implement pagination. The first call to the action can take the following params:
- `permitted_attributes` to be filtered on. Any attributes that are not permitted and not reserved for other purposes will be discarded and ignored.
- `order_by` that will take a comma-separated list of attributes to order the result by, for example `order_by=version,created_at:desc`. If a direction is not specified, it will default to `asc`.
- `limit` that will determine the maximum number of results to return per page. This value should default to some conservative amount, for example `25`, and be configured to not exceed a value such as `100`.

This call will return a response with the properly filtered, ordered, and paginated data, as well as a `meta` object which will contain a `next_cursor` field. This field will contain a `Base64` encoded string representation of the entire initial query. In addition, it will include cursor information pertaining to the last returned item in the response dataset. This cursor information will include the item's `id` as well as cursor locations for all attributes specified in the `order_by` param. This will allow subsequent requests to be made with just the `cursor` param and an optional `limit` param.

An example of this is as follows:

```
/replays?user_id=1&order_by=version,created_at:desc&limit=10

{
  data: [
    ...,
    {
      id: 10,
      version: 100,
      created_at: 01/01/2000
    }
  ],
  meta: {
    next_cursor: "aWQ6MTA6ZGVzYyx2ZXJzaW9uOjEwMDphc2MsY3JlYXRlZF9hdDowMS8wMS8y\nMDAwOmRlc2MsdXNlcl9pZDoxLGxpbWl0OjEw\n"
  }
}
```

`next_cursor` decodes to the following:

```
version:100:asc,created_at:01/01/2000:desc,id:10:desc,user_id:1,limit:10
```

`limit` is a reserved keyword used for limiting. `user_id` is a filter because it doesn't have an order direction associated with it. `id`, `version`, and `created_at` all correspond to their values in the last item in the result set. Note that ordering in the `order_by` param is important, since ordering is sequential. `id` is always added as the last order option to break any ties, since `id` is guaranteed to be immutable and unique within a given dataset. This also means that any request that doesn't specify an order will default to descending `id` order.

In order to get the next page of results, a client would make the following request:

```
/replays?cursor=aWQ6MTA6ZGVzYyx2ZXJzaW9uOjEwMDphc2MsY3JlYXRlZF9hdDowMS8wMS8y\nMDAwOmRlc2MsdXNlcl9pZDoxLGxpbWl0OjEw\n
```

Alternatively, to update the `limit` of the response, the client could request:

```
/replays?cursor=aWQ6MTA6ZGVzYyx2ZXJzaW9uOjEwMDphc2MsY3JlYXRlZF9hdDowMS8wMS8y\nMDAwOmRlc2MsdXNlcl9pZDoxLGxpbWl0OjEw\n&limit=25
```

This would override the `limit` encoded in the `cursor` and update the following `cursor` to include the new `limit`.

Note that a request similar to the following, where a cursor is provided along with an attribute filter, the API will return a `400` bad request since it is unclear how such a scenario would be resolved:

```
/replays?cursor=aWQ6MTA6ZGVzYyx2ZXJzaW9uOjEwMDphc2MsY3JlYXRlZF9hdDowMS8wMS8y\nMDAwOmRlc2MsdXNlcl9pZDoxLGxpbWl0OjEw\n&user_id=10
```