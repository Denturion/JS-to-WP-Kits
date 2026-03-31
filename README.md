# JS-to-WP Starter Kits

Ready-to-use `config.json` files for the [JS-to-WP Scaffolder](https://github.com/Denturion/JS-to-WP-scaffolder).

Each kit is a single JSON file. Feed it into the scaffolder and get a full, working WordPress plugin structure in seconds — PSR-4 namespaced PHP, REST API routes, and a React admin panel.

---

## Kits

### 📝 Blog Plugin Kit — `blog-plugin-kit.config.json`

A blogging plugin scaffold with settings for posts per page, excerpt length, comment toggling, and a featured category slug. Wires up a REST API controller and React admin panel out of the box.

**Use this for:** custom blogging functionality, content-heavy sites, headless WordPress setups.

---

### 🔌 API Integration Kit — `api-integration-kit.config.json`

Securely proxy any external API through WordPress. The API key is stored server-side via `get_option()` and injected into outgoing requests — it never touches the browser.

Includes settings for: API key, base URL, request timeout, caching toggle, and cache TTL.

**Use this for:** connecting to third-party APIs (weather, payments, CRM, etc.), building proxy REST endpoints.

---

### 🛒 WooCommerce Addon Kit — `woocommerce-addon-kit.config.json`

A scaffold for extending WooCommerce. Adds custom product meta, pre-wires WooCommerce hook handlers, exposes a REST endpoint for extended product data, and includes a React settings panel.

**Use this for:** WooCommerce extensions, custom product fields, shop customisations.

---

## Usage

1. Install the scaffolder globally:

```bash
npm install -g js-to-wp-scaffolder
```

2. Run it with any kit config:

```bash
wp-scaffold blog-plugin-kit.config.json --output ./plugins
```

3. Install dependencies and build:

```bash
cd plugins/blog-plugin
composer install
cd src/Admin && npm install && npm run build
```

4. Copy the plugin folder to `wp-content/plugins/` and activate in WordPress.

---

## Customising a Kit

Each config is just JSON — open it, update the `plugin` block with your name and namespace, then tweak `settings` to match what your plugin needs. The scaffolder re-reads the config on every run, so you can iterate freely.

See the [scaffolder README](https://github.com/Denturion/JS-to-WP-scaffolder) for the full config schema.

---

## License

MIT — free to use, fork, and adapt.
