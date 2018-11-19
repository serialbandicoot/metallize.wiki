# Welcome to the metallize wiki!

## The Basics - Interacting with objects 

### Initilize

```ruby
@metz = Metallize.new(:chrome)
@page = @metz.get "http://example.com"
```

### Link

Links can be identified with:
```ruby 
:id
:text
:href
:class
```

**link example**

```ruby
link = @page.link_with(text: 'Link Text')
link.click
```

**links example**

```ruby
links = @page.links_with(text: 'Text')
links[0].click
```

### Forms

Access the form and add in the fields required.

```ruby
form = @page.forms.first
form['input_name'] = 'new input value'
form.submit
```

Forms can be searched with form_with and forms_with. 

```ruby
form = @page.form_with(name: 'FormName')
form['input_name'] = 'new input value'
form.submit
```

Submit can also take a parameter of the button name. 

```ruby
form.submit('btnName')
```