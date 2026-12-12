# WebAPI Starter

The basic Drupal API site template: a documented, read-only JSON:API on a
small editorial content model.


## Table of contents

- Features
- Requirements
- Installation
- Configuration
- Usage


## Features

- JSON:API served from `/api`, and read-only.
- OAuth 2.0 with Simple OAuth and consumers, and HTTP Basic authentication.
- OpenAPI documents for JSON:API and REST, rendered with Swagger UI.
- The Webpage content type with Display Builder and the editorial
  workflow, the Tags vocabulary, and a contact webform at `/form/contact`.
- The core standard recipe: text formats, the administrator and content
  editor roles.
- Webmaster, Editorial and Management dashboards.
- A page, `/api-and-docs`, that explains the API.
- The UIkit themes: UI Suite UIkit for the site, UIkit Admin for the back office.
- Registration is closed: an administrator creates the accounts.


## Requirements

Drupal core `^11.4`. The recipe applies
[Web API](https://www.drupal.org/project/webapi),
[Webpage](https://www.drupal.org/project/webpage) and
[Web Dashboard](https://www.drupal.org/project/webdash).

Display Builder is a beta release, so the project needs
`"minimum-stability": "beta"` or lower.

Swagger UI needs its library at `web/libraries/swagger-ui`. Web API
requires `swagger-api/swagger-ui`, a plain Composer `library` that lands in
`vendor/`. Require a `drupal-library` package of Swagger UI that replaces it,
as the `require-dev` of this project does, so the usual
`type:drupal-library` installer path puts it in place. The Webships Project
template brings the library.


## Installation

With the [Webships Project](https://www.drupal.org/project/webships_project)
template, in a new DDEV project:

```
mkdir my-api && cd my-api
ddev config --project-type=drupal --docroot=web
ddev start
ddev composer create-project drupal/webships_project:~12.0
ddev restart
ddev drush site:install ../recipes/webapi_starter -y --account-name=webmaster
```

`ddev restart` picks up the `.ddev/config.yaml` the template ships. The path of
the site template is relative to the Drupal root.

Or on an existing site, with the Swagger UI library of the requirements
above:

```
ddev composer require drupal/webapi_starter
ddev drush recipe ../recipes/webapi_starter
```


## Configuration

- JSON:API is read-only, which is what the Drupal Security Team
  recommends. Turn write operations on at `/admin/config/services/jsonapi`
  only when the site needs them, then rebuild the cache.
- OAuth 2.0 consumers: `/admin/config/services/consumer`.
- CORS lives in `sites/default/services.yml` under `cors.config`. No module
  or recipe can ship it, so set it per site.


## Usage

`/api` lists every resource the site serves. Content is at
`/api/node/webpage` and tags at `/api/taxonomy_term/tags`.

Swagger UI is at `/admin/config/services/openapi/swagger/jsonapi` and needs
the "access openapi api docs" permission. The OpenAPI document itself is at
`/openapi/jsonapi`.

## Sponsor

This project is free and open source. If it helps your team, please [sponsor Webship](https://webship.co/sponsor). Sponsorship keeps the Webship projects working with every new Drupal release.
