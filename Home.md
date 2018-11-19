# Welcome to the metallize wiki!

## The Basics - Interacting with objects 

### Initilize

```ruby
@metz = Metallize.new(:chrome)
@page = @metz.get "http://example.com"
```

### Link

```ruby
link = @page.link_with(text: 'Link Text')
link.click
```

### Links

```ruby
links = @page.links_with(text: 'Text')
links[0].click
```