# @magicpages/ghost-typesense

Add powerful search to your Ghost blog with Typesense. This monorepo provides everything you need:

- 🔍 **Search UI**: Beautiful, accessible search interface
- 🤖 **CLI Tool**: Easy content syncing and management
- 🪝 **Webhook Handler**: Real-time content updates

## Quick Start

### 1. Set Up Typesense

You'll need:
- A Typesense instance ([cloud](https://cloud.typesense.org) or [self-hosted](https://typesense.org/docs/guide/install-typesense.html))
- Admin API key (for syncing content)
- Search-only API key (for the search UI)

### 2. Add Search to Your Theme

There are two ways to add search to your Ghost site:

#### Option 1: Replace Ghost's Default Search (Recommended)

Add to your `config.[environment].json`:
```json
"sodoSearch": {
    "url": "https://unpkg.com/@magicpages/ghost-typesense-search-ui/dist/search.min.js"
}
```

Or set the environment variable:
```bash
sodoSearch__url=https://unpkg.com/@magicpages/ghost-typesense-search-ui/dist/search.min.js
```

#### Option 2: Code Injection

If you're using a managed host like Ghost(Pro), add this to your site's code injection (Settings → Code injection → Site Header):

```html
<script src="https://unpkg.com/@magicpages/ghost-typesense-search-ui/dist/search.min.js"></script>
```

You can also self-host the `search.min.js` and add that URL instead of `https://unpkg.com/@magicpages/ghost-typesense-search-ui/dist/search.min.js`.

> **Self-hosting note:** the default modal layout needs only `search.min.js`. If you opt into the `palette` or `discovery` layout (see below), the widget lazily loads `palette.min.js` / `discovery.min.js` from the **same directory** as `search.min.js`, so deploy those chunks alongside it. unpkg and the npm package already include them.

For either of these options, you'll then need to add a code injection into your site's header to configure the search UI:

```
<script>
  window.__MP_SEARCH_CONFIG__ = {
    typesenseNodes: [{
      host: 'your-typesense-host',
      port: '443',
      protocol: 'https'
    }],
    typesenseApiKey: 'your-search-only-api-key',
    collectionName: 'ghost',
    theme: 'system'  // Optional: 'light', 'dark', or 'system'
  };
</script>
```

#### Choosing a UI layout

The widget ships three interchangeable layouts, selected with `uiStyle`:

- `'modal'` *(default)* — a centered modal with rich result rows; supports a `list` or `grid` template.
- `'palette'` — a keyboard-first command palette (⌘K idiom) with grouped results and recent searches.
- `'discovery'` — a two-pane content explorer with a live preview and a facet rail.

```html
<script>
  window.__MP_SEARCH_CONFIG__ = {
    // ... required config
    uiStyle: 'discovery'  // 'modal' (default) | 'palette' | 'discovery'
  };
</script>
```

To trim result rows, set `showDates: false` to hide post dates in every layout, or `showGroupLabels: false` to drop the palette's group headings (Posts, Tags, Authors, Recent searches). Both default to `true`.

To match your site's typography, set `fontFamily` to `'theme'` (Ghost's custom fonts from Settings → Design, otherwise your theme's body font), `'sans'`, `'serif'` or `'mono'`. It defaults to `'system'`, the stack the widget has always used. For any other font, set `--mp-font` (and optionally `--mp-font-heading` for result titles) on `magicpages-search` from Code Injection; see [Fonts](packages/search-ui/README.md#fonts).

To link readers to author profile pages from search, set `showAuthorProfiles: true` — see [Author profiles](packages/search-ui/README.md#author-profiles).

The install line is identical for every layout — one `<script>` tag. Only the layout you choose is downloaded by the reader. See the [search-ui README](packages/search-ui/README.md#ui-layouts) for the full layout, keyboard, theming, facet, and i18n reference.

### 3. Initial Content Sync

1. Install the CLI:
```bash
npm install -g @magicpages/ghost-typesense-cli
```

2. Create `ghost-typesense.config.json`:
```json
{
  "ghost": {
    "url": "https://your-ghost-blog.com",
    "key": "your-content-api-key",
    "version": "v5.0"
  },
  "typesense": {
    "nodes": [{
      "host": "your-typesense-host",
      "port": 443,
      "protocol": "https"
    }],
    "apiKey": "your-admin-api-key"
  },
  "collection": {
    "name": "ghost"
  }
}
```

3. Initialize and sync:
```bash
ghost-typesense init --config ghost-typesense.config.json
ghost-typesense sync --config ghost-typesense.config.json
```

If any imports remain unconfirmed, `sync` exits with status 1. Check the errors, fix the cause and rerun only `sync`. It upserts by post ID. Running `init` again would delete and recreate the collection.

### 4. Set Up Real-Time Updates (Optional)

To keep your search index in sync with your content:

1. Deploy the webhook handler to Netlify:

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/magicpages/ghost-typesense)

2. Set these environment variables in Netlify (Site settings → Environment variables):
```bash
GHOST_URL=https://your-ghost-blog.com
GHOST_CONTENT_API_KEY=your-content-api-key  # From Ghost Admin
TYPESENSE_HOST=your-typesense-host
TYPESENSE_API_KEY=your-admin-api-key  # Typesense Admin API key
COLLECTION_NAME=ghost  # Must match search config
WEBHOOK_SECRET=your-secret-key  # Generate a random string
```

3. Set up webhooks in Ghost Admin:
   - Go to Settings → Integrations
   - Create/select a Custom Integration
   - Give it a name (e.g. "Typesense Search")
   - Add these webhooks:

| Event | Target URL |
|---|---|
| Post published | https://your-site.netlify.app/.netlify/functions/handler?secret=your-secret-key |
| Post updated | https://your-site.netlify.app/.netlify/functions/handler?secret=your-secret-key |
| Post deleted | https://your-site.netlify.app/.netlify/functions/handler?secret=your-secret-key |
| Post unpublished | https://your-site.netlify.app/.netlify/functions/handler?secret=your-secret-key |

Now your search index will automatically update when you publish, update, or delete posts!

## Semantic search

By default search is purely lexical. You can optionally enable **semantic (hybrid) search**, where Typesense ranks results by a fusion of keyword relevance and vector similarity — so a query matches on meaning, not just shared words. This needs no extra infrastructure: Typesense generates the embeddings itself.

### 1. Add an embedding field to the collection schema

Add a `float[]` field with an `embed` block to your `collection.fields` in `ghost-typesense.config.json`. The `from` fields are the content Typesense embeds; `model_config.model_name` selects the model.

```json
{
  "collection": {
    "name": "ghost",
    "fields": [
      { "name": "embedding", "type": "float[]", "optional": true,
        "embed": {
          "from": ["title", "plaintext", "excerpt"],
          "model_config": { "model_name": "ts/all-MiniLM-L12-v2" }
        }
      }
    ]
  }
}
```

> When you provide a custom `fields` array, the required content fields (`id`, `title`, `url`, `slug`, `html`, `plaintext`, `excerpt`, `published_at`, `updated_at`) are still enforced and merged in automatically, so you only need to add the `embedding` field itself.

**Models.** You can use a built-in Typesense model (e.g. `ts/all-MiniLM-L12-v2`) which runs locally on the Typesense server at no per-document cost, or an external provider by passing its details in `model_config` (for example an OpenAI model with `model_name`, `api_key`). Built-in models keep everything self-contained; external models can offer higher quality at a per-document API cost.

Then `init` and `sync` as usual — Typesense embeds each document at index time:

```bash
ghost-typesense init --config ghost-typesense.config.json
ghost-typesense sync --config ghost-typesense.config.json
```

### 2. Enable hybrid querying in the search UI

Set `semanticSearch: true` in your search config — see the [search-ui semantic search docs](packages/search-ui/README.md#semantic-search). By default the widget biases hybrid results toward keyword matches (`semanticAlpha: 0.2`) and drops distant vector-only matches (`semanticDistanceThreshold: 0.8`), both tunable — see [Keeping hybrid results relevant](packages/search-ui/README.md#keeping-hybrid-results-relevant).

To make **author names** matchable as a keyword query (e.g. searching a contributor's name), set `searchAuthors: true` — see [Searchable fields](packages/search-ui/README.md#searchable-fields).

### Requirements and tradeoffs

- **Typesense version.** Auto-embedding with built-in models requires Typesense **v0.25.0 or newer** (the build that ships the ML models). External-provider embedding is available from the same versions.
- **Memory.** Vector fields meaningfully increase a collection's RAM footprint. Benchmark on a representative slice of your content before enabling it for a large blog.
- **Index time.** Generating embeddings adds latency to syncing. Built-in models add CPU time on the Typesense server; external providers add per-document API calls (and their cost). Large initial syncs take noticeably longer than lexical-only indexing.

## Members-only content

**By default, only public published posts are indexed.** Members-only and paid posts are skipped entirely, so a blog that publishes mostly gated content will have a near-empty search index.

You can opt in to indexing gated posts as **redacted** documents — discoverable in search, but without exposing the protected body. Set `indexGatedContent` on the collection config:

```json
{
  "collection": {
    "name": "ghost",
    "indexGatedContent": true
  }
}
```

With it enabled:

- Non-public posts (`members`, `paid`, tier-restricted) are indexed with their **title, excerpt, URL, tags, and feature image**, plus a `visibility` field.
- The searchable text is limited to the public excerpt (falling back to the title). The post's body is **never read or indexed** — this package uses Ghost's Content API, which only ever returns the public preview for gated posts, and the indexer ignores the body regardless. There is no protected text in the index to leak.
- The search UI badges these results by gate — **Members** for anything a free signup can read, **Paid members** for paid and tier-restricted posts (see [gated results](packages/search-ui/README.md#gated-results)) — turning gated posts into discoverable lead magnets without sending a free subscriber somewhere they cannot read.

For real-time updates, set `INDEX_GATED_CONTENT=true` on the webhook handler to mirror this behaviour.

## Excluding individual posts

Some posts shouldn't be searchable at all — landing pages, legal/policy pages, internal notes. Tag them and they're kept out of the index entirely (and, via the webhook handler, an edit that *adds* the tag de-indexes the post).

By default the indexer excludes any post carrying the **`#no-search-index`** tag (a Ghost internal tag — `#`-prefixed tags are hidden from your site's public output anyway). Override the list — or disable it — with `excludeTags` on the collection config:

```jsonc
"collection": {
    "name": "posts",
    "excludeTags": ["#no-search-index", "Internal"]  // [] disables exclusion
}
```

Each value is matched case-insensitively against a post's Ghost tag **names and slugs**, so the internal-tag form (`#no-search-index` / `hash-no-search-index`) is caught however the tag was created.

## Packages

| Package | Description |
|---------|-------------|
| [@magicpages/ghost-typesense-search-ui](packages/search-ui/README.md) | Search interface that matches your Ghost theme |
| [@magicpages/ghost-typesense-cli](packages/cli/README.md) | CLI tool for content syncing |
| [@magicpages/ghost-typesense-webhook](packages/webhook-handler/README.md) | Webhook handler for real-time updates |

## License

MIT © [MagicPages](https://www.magicpages.co)
