> Hey Ruby lovers. My apologies, but this service has been shut down. Ruby and Rails are not so relevant as they were in 2020, so it's no longer worth the cost of keeping the site up and running. Pour one out for Ruby and let's move on!

![logo](https://user-images.githubusercontent.com/2289/105571749-670d2100-5d07-11eb-8ca2-b9dd81a849ba.png)

# gem.wtf

Type a short URL to jump straight to any Ruby gem's repository page.

## Examples

- [gem.wtf/nokogiri](https://gem.wtf/nokogiri)
- [gem.wtf/faker](https://gem.wtf/faker)
- [gem.wtf/rails](https://gem.wtf/rails)
- [gem.wtf/gemoji](https://gem.wtf/gemoji)
- [gem.wtf/stamp](https://gem.wtf/stamp)

## How it Works

- A request is made to the [RubyGems.org API](https://guides.rubygems.org/rubygems-org-api/) to fetch the gem's metdata.
- If a `source_code_uri` is in the metadata, you'll be redirected to it.
- If a `documentation_uri` is in the metadata, you'll be redirected to it.
- If neither of those are present, you'll be redirected to `rubygems.org/gems/<gem-name>`

## Repository

[github.com/zeke/gem.wtf](https://github.com/zeke/gem.wtf)

## License

MIT

## See Also

- [ghub.io](https://ghub.io) - a similar service, but for npm packages
- [rubydoc.info/gems](https://rubydoc.info/gems) - "your source for open source Ruby library documentation, generating fresh docs for Gems and popular Git repositories."
