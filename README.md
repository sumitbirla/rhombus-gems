# rhombus_gems

The shared Rhombus Rails engines, one gem per folder. Each folder keeps its
own gemspec, so an app lists only the gems it needs, and Bundler finds each
one by its `.gemspec`.

| Gem | Depends on | What it covers |
|---|---|---|
| `rhombus_core` | — | Users, affiliates, settings, admin layout and assets |
| `rhombus_cms` | core | Pages, articles, menus, pictures, FAQs, locations |
| `rhombus_billing` | core | Invoices, payments, credit card transactions, service packages |
| `rhombus_ticketing` | cms | Support cases and queues |
| `rhombus_marketing` | core | Email lists, blasts, campaigns |
| `rhombus_store` | core, billing, marketing | Orders, shipments, products, inventory |
| `rhombus_edi` | core | EDI tasks, FTP servers and logs (not updated since 2020) |

Private engines (callcenter, astrology, pbx) live in their own repos.

## Using it in an app

```ruby
git "https://github.com/sumitbirla/rhombus_gems", branch: "master" do
  gem "rhombus_core"
  gem "rhombus_cms"
  gem "rhombus_billing"
  # …only the gems this app uses
end
```

All gems from this repo share one revision in `Gemfile.lock`, so they can't
drift out of step with each other.

## Releasing

1. Commit and push here.
2. In each app: `bundle update rhombus_core --conservative` (any one gem from
   this repo moves them all), then commit `Gemfile.lock` and deploy.
3. On servers only `git pull` and `bundle install`; never `bundle update`.

## Working on the gems locally

```bash
bundle config set local.rhombus_core /path/to/rhombus_gems
```

Run that once in the app. The setting is keyed by a gem name, but it switches
the whole repo, so every gem from it loads from your checkout. Your checkout
must be on the branch the Gemfile names (`master`). Undo it with
`bundle config unset local.rhombus_core`.

## History

Each gem's full history was imported from its old repo
(`sumitbirla/rhombus_core`, `rhombus_store`, …) with paths moved into its
folder, so `git log -- rhombus_store/...` reaches back to the start.
