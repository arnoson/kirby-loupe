<p align="center">
  <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./.github/logo-dark.svg">
      <img src="./.github/logo-light.svg" alt="" />
  </picture>
</p>

<h1 align="center">Kirby Loupe</h1>

A thin wrapper around [Loupe](https://github.com/loupe-php/loupe/), an SQLite based, PHP-only fulltext search engine.

## Key Features

- 🎯 Typo tolerant / fuzzy search
- 🔍 Filtering and sorting
- 📄 Built-in pagination
- 🌍 Works everywhere, no SQLite extensions needed
- ⚡ Very fast

## Compatibility

| Kirby Loupe | Kirby   |
| ----------- | ------- |
| `^2.0`      | 6       |
| `<= 1.x`    | 4 and 5 |

## Install

Make sure you have `pdo_sqlite` available and your installed SQLite version is at least `3.35.0`. Then run:

```bash
composer require arnoson/kirby-loupe
```

## Usage

You have to [index](#reindex) your existing content once. After the initial indexing the index will be updated automatically via Kirby's page hooks.

```php
// Inside your template/controller.

$results = KirbyLoupe::search(
  // See https://github.com/loupe-php/loupe/blob/main/docs/searching.md#query
  query: "...",

  //  See https://github.com/loupe-php/loupe/blob/main/docs/searching.md#filter
  filter: "interests = 'music'",

  // See https://github.com/loupe-php/loupe/blob/main/docs/searching.md#sort
  sort: ["title:asc"],

  // Loupe always paginates the results, default is 20.
  paginate: 100,
);

foreach ($results as $result) {
  echo $result->title();
}
```

## Options

```php
'arnoson.kirby-loupe' => [
    // Which pages to include in the search.
    'pages' => fn($page) => $page->intendedTemplate()->name() === 'item',

    // Which fields to include in the search.
    'fields' => [
        // Can be just the field name ...
        'title',
        // or a callback, transforming the field for better searching.
        'text' => fn($page) => strip_tags($page->text()),
        // loupe also supports so called multi fields (arrays) allowing you to
        // do advanced filtering.
        'interests' => fn($page) => $page->interests()->split(),
    ],

    // Which fields to include in the text search, default is all fields.
    'searchable' => ['title', 'text'],

    // Which fields to include in the filtering.
    'filterable' => ['interests'],

    // Which fields to include in the sorting.
    'sortable' => ['title'],

    // Additional loupe configuration, see: https://github.com/loupe-php/loupe/blob/main/docs/configuration.md
    'configuration' => fn() => Loupe\Loupe\Configuration::create()
      ->withLanguages(['en', 'fr', 'de']),
]
```

## Reindex

This plugin will automatically update Loupe's search index via page hooks. But for your initial content, or after you have manually uploaded content, you will need to index your site explicitly. To do so you can:

Use the [Kirby CLI](https://github.com/getkirby/cli)

```sh
kirby loupe:reindex
```

Or use the panel field

```yaml
fields:
  reindex:
    type: loupe-reindex
```

As indexing large numbers of pages (thousands) can potentially break due to maximum execution time, especially on shared hosting, indexing via the Panel is done in chunks. The default is `100`, so 100 pages will be indexed at a time and a progress bar will be displayed. If you only have a small number of pages, or a good enough server, you can disable chunks and index all pages at once.

```yaml
fields:
  reindex:
    type: loupe-reindex
    chunk: false # disable chunks
    chunk: 500 # or increase chunk size
```

Reindexing via the Panel requires the `reindex` permission. All roles have it by default. To prevent a role from reindexing (and from clearing the index), disable it in the role's blueprint:

```yaml
# site/blueprints/users/editor.yml
title: Editor
permissions:
  arnoson.kirby-loupe:
    reindex: false
```

## Pagination

The result has a pagination attached, so you can build your navigation, see the `/example/site/templates/default` for a full example.

```php
<a href="<?= $results->pagination()->prevPageURL() ?>">‹</a>
<a href="<?= $results->pagination()->nextPageURL() ?>">›</a>
```

This uses Kirby's native pagination class. You can pass advanced navigation options in `search()`:

```php
KirbyLoupe::search(
  paginate: [
    "limit" => 50,
    "method" => "query",
    "variable" => "p",
  ],
);
// This will use 50 results per page and URLs in the format example.com/?p=10
```

## Loupe Search Result

```php
// Access to the raw loupe search result.
dump($results->searchResult()->getHits());
```

See `example/site/templates/default.php` for a more advanced example.
