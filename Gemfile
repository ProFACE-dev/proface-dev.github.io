source "https://rubygems.org"

# The managed Pages builder uses Ruby 3.3.4; allow local 3.3 patch updates.
ruby ">= 3.3.4", "< 3.4"

# this site is built on github-pages
group :jekyll_plugins do
  gem "github-pages", "= 232"
end

#
# gems from `jekyll new`
#
# Windows and JRuby does not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1", :platforms => [:mingw, :x64_mingw, :mswin]

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds since newer versions of the gem
# do not have a Java counterpart.
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]
