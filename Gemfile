source "https://rubygems.org"

gem "jekyll", "~> 4.4"
gem "webrick"

# Ruby 4.0 moved these out of the default gems; mini_magick (via
# jekyll-favicon) and jekyll-spaceship still require them.
gem "benchmark"
gem "ostruct"

# liquid 4 requires bigdecimal, a bundled gem since Ruby 3.4 that Bundler
# only loads when the Gemfile names it.
gem "bigdecimal"

group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-paginate"
  gem "jekyll-sitemap"
  gem "jekyll-admin"
  gem "jekyll-seo-tag"
  gem "jekyll-email-protect"
  gem "jekyll-spaceship"
  gem "jekyll-favicon"
  gem "jekyll-coffeescript"
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: [:windows, :jruby]

# Performance-booster for watching directories on Windows
gem "wdm" if Gem.win_platform?
