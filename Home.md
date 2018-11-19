# Welcome to the metallize wiki!

## The Basics - Interacting with objects 

### Initilize

```ruby
@metz = Metallize.new(:chrome)
@page = @metz.get "http://example.com"
```

### Links

```ruby
link = @page.link_with(text: 'Link Text')
```