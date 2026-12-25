---
name: wp-rest-api
description: "Building, extending or debugging WordPress REST API endpoints: register_rest_route, WP_REST_Controller classes, schema and argument validation, permission_callback and authentication, response shaping, register_rest_field/register_meta, exposing CPTs/taxonomies via show_in_rest."
compatibility: "Targets WordPress 7.0+ (PHP 7.4.0+). Filesystem-based agent with bash + node. Some workflows require WP-CLI."
metadata:
  opencode/autoinvoke: true
---

# WordPress REST API endpoints

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Covers creating/updating routes, debugging 401/403/404 and permission/nonce problems, custom fields/meta in responses, exposing custom post types or taxonomies, schema plus argument validation, and response links/embedding/pagination.

Inputs needed: repo root and target plugin/theme/mu-plugin entrypoint; desired namespace and version (e.g. `my-plugin/v1`) with routes; authentication mode (cookie + nonce, application passwords, or an auth plugin); WordPress version constraints, called out if below 7.0.

## 0. Triage and existing REST usage

```bash
node skills/wp-project-triage/scripts/detect_wp_project.mjs
```

Then search the codebase for `register_rest_route`, `WP_REST_Controller`, `rest_api_init`, and `show_in_rest` / `rest_base` / `rest_controller_class`. In a full site repo, pick the specific plugin or theme first.

## 1. Pick the approach

- **Expose a CPT/taxonomy under `wp/v2`:** `show_in_rest => true`, `rest_base` if needed, optionally `rest_controller_class`. See `references/custom-content-types.md`.
- **Custom endpoints:** `register_rest_route()` on `rest_api_init`, with a `WP_REST_Controller` subclass for anything non-trivial. See `references/routes-and-endpoints.md` and `references/schema.md`.

## 2. Register routes safely

- Unique namespace (`vendor/v1`); `wp/*` is core's, avoid it.
- `permission_callback` always provided — `__return_true` for genuinely public endpoints.
- Method constants from `WP_REST_Server::READABLE/CREATABLE/EDITABLE/DELETABLE`.
- Data returned via `rest_ensure_response()` or `WP_REST_Response`; errors via `WP_Error` with an explicit `status`.

Detail: `references/routes-and-endpoints.md`.

## 3. Validate and sanitize arguments

`args` definitions carry `type`, `default`, `required`, `validate_callback` and `sanitize_callback`. JSON Schema validation via `rest_validate_value_from_schema`, then `rest_sanitize_value_from_schema`, is preferred. Endpoints read `WP_REST_Request`, never `$_GET`/`$_POST` directly. See `references/schema.md`.

## 4. Responses, fields, links

- Core fields are never removed from default endpoints; add fields instead.
- Computed fields use `register_rest_field`; meta uses `register_meta` with `show_in_rest`, and `object`/`array` meta defines its schema in `show_in_rest.schema`.
- Unfiltered post content (e.g. ToC plugins injecting HTML) comes from `?context=edit` exposing `content.raw`, auth required; pair with `_fields=content.raw` to keep responses small.
- Related-resource links via `WP_REST_Response::add_link()`.

See `references/responses-and-fields.md`.

## 5. Authentication and authorization

wp-admin/JS clients: cookie auth plus `X-WP-Nonce` (action `wp_rest`). External clients: application passwords (basic auth) or an auth plugin. `permission_callback` performs capability checks — authorization, not merely "logged in". See `references/authentication.md`.

## 6. Client-facing behaviour

Discovery must work (`Link` header or `<link rel="https://api.w.org/">`). Support `_fields`, `_embed`, `_method`, `_envelope` and pagination headers; remember `per_page` caps at 100. See `references/discovery-and-params.md`.

## Verification

- `/wp-json/` index lists your namespace.
- `OPTIONS` on the route returns its schema, when provided.
- Expected data returned; permission failures are 401/403 as appropriate.
- CPT/taxonomy routes appear under `wp/v2` when `show_in_rest` is true.
- Repo lint/tests and PHP/JS build steps pass.

## Debugging entry points

- 404: `rest_api_init` not firing, route typo, or permalinks off (try `?rest_route=`).
- 401/403: missing nonce/auth, or an over-strict `permission_callback`.
- `_doing_it_wrong` about missing `permission_callback`: add it (`__return_true` if public).
- Invalid params: missing/incorrect `args` schema or validation callbacks.
- Missing fields: `show_in_rest` false, meta unregistered, or the CPT lacking `custom-fields` support.

## Escalation

Version support or behaviour unclear: REST API Handbook and core docs before inventing patterns.
