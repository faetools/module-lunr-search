Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-lunr-search
```

The search reads the list of pages that [module-index](https://github.com/faetools/module-index) writes, so the home page needs a JSON version:

```yaml
outputs:
  home:
    - HTML
    - RSS
    - JSON
```

Then put the box into a page with the shortcode `{{< search >}}`, or into a layout, once per page:

```go-html-template
{{ partial "search" . }}
```

Each page also needs the bundles of [module-css-bundler](https://github.com/faetools/module-css-bundler) and [module-js-bundler](https://github.com/faetools/module-js-bundler): `{{ partial "head/css" . }}` in its head and `{{ partial "footer/js" . }}` at its end.
