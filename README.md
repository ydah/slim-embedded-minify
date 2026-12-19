<div align="center">

# SlimEmbeddedMinify

<p align="center">
  <a href="https://rubygems.org/gems/slim-embedded-minify"><img src="https://img.shields.io/gem/v/slim-embedded-minify?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/slim-embedded-minify"><img src="https://img.shields.io/gem/dt/slim-embedded-minify?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="slim-embedded-minify.gemspec"><img src="https://img.shields.io/badge/Ruby-2.7%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 2.7.0"></a>
  <a href="https://github.com/ydah/slim-embedded-minify/actions/workflows/minitest.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/slim-embedded-minify/minitest.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/slim-embedded-minify/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/slim-embedded-minify/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://github.com/ydah/slim-embedded-minify/actions/workflows/zizmor.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/slim-embedded-minify/zizmor.yml?style=flat-square&amp;branch=main&amp;label=zizmor" alt="zizmor status"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/slim-embedded-minify/issues"><img src="https://img.shields.io/github/issues/ydah/slim-embedded-minify?style=flat-square&amp;label=issues" alt="Open issues"></a>
  <a href="https://www.rubydoc.info/gems/slim-embedded-minify"><img src="https://img.shields.io/badge/%F0%9F%93%9ARubyDoc-documentation-informational.svg" alt="RubyDoc"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> · <a href="#usage">Usage</a> · <a href="#contributing">Contributing</a> · <a href="#license">License</a>
</p>

</div>

A slim file to minify embedded code.

## Overview

Remove comments and unnecessary blank lines in the [css or javascript embedding](https://github.com/slim-template/slim#embedded-engines-markdown-) of your Slim files when embedding them in HTML.

### Example

You have a Slim file like this:

```slim
html
  head
    title My Slim Template
  body
    h1 Welcome to Slim!
    css:
      /* Slim supports embedded css */


      body { background-color: #ddd; }
    javascript:
      // Slim supports embedded javascript
      alert('Slim supports embedded javascript!')
```

If this gem is not applied, the HTML will look like the following:

```html
<html>
  <head>
    <title>My Slim Template</title>
  </head>
  <body>
    <h1>
      Welcome to Slim!
    </h1>
    <style>
      /* Slim supports embedded css */


      body { background-color: #ddd; }
    </style>
    <script>
      // Slim supports embedded javascript
      alert('Slim supports embedded javascript!')
    </script>
  </body>
</html>
```

Applying this gem will remove unnecessary blank lines and comments:

```html
<html>
  <head>
    <title>My Slim Template</title>
  </head>
  <body>
    <h1>
      Welcome to Slim!
    </h1>
    <style>
      body { background-color: #ddd; }
    </style>
    <script>
      alert('Slim supports embedded javascript!')
    </script>
  </body>
</html>
```

## Installation

Add this line to your application's Gemfile:

```ruby
# Gemfile
gem 'slim'
gem 'slim-embedded-minify'
```

And then execute:

```
bundle install
```

## Usage

All you have to do is add this gem to your Gemfile.
No additional configuration or changes to your code are required.

```ruby
# Gemfile
gem 'slim'
gem 'slim-embedded-minify'
```

## Supported Embedded Engines

This gem supports minification for the following Slim embedded engines:

| Engine | Comment Removal | Blank Line Removal |
|--------|----------------|-------------------|
| `css:` | `/* */` | ✓ |
| `javascript:` | `//`, `/* */` | ✓ |
| `scss:` | `/* */` (after compilation) | ✓ |
| `sass:` | `/* */` (after compilation) | ✓ |
| `less:` | `/* */` (after compilation) | ✓ |
| `coffee:` | `//`, `/* */` (after compilation) | ✓ |

### Note on Compile-time Engines

For `scss:`, `sass:`, `less:`, and `coffee:` engines, the minification is applied
to the compiled output (CSS or JavaScript), not the source code. This means:

- SCSS/Sass/Less single-line comments (`//`) are already removed during compilation
- Only CSS-style comments (`/* */`) remain and are removed by this gem
- CoffeeScript comments become JavaScript comments after compilation and are then removed

These engines require their respective compiler gems to be installed; if a compiler is
missing, Slim will raise an error when compiling the embedded code.

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/ydah/slim-embedded-minify. This project is intended to be a safe, welcoming space for collaboration, and contributors are expected to adhere to the [code of conduct](https://github.com/ydah/slim-embedded-minify/blob/main/CODE_OF_CONDUCT.md).

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).

## Code of Conduct

Everyone interacting in the Slim::Embedded::Minify project's codebases, issue trackers, chat rooms and mailing lists is expected to follow the [code of conduct](https://github.com/ydah/slim-embedded-minify/blob/main/CODE_OF_CONDUCT.md).
