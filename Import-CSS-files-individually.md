In your `layout.html.erb` replace:

This:

```html
<%= stylesheet_link_tag :all, "data-turbo-track": "reload" %>
```

With:

```html
<%= stylesheet_link_tag "_reset", "data-turbo-track": "reload" %>
<%= stylesheet_link_tag "animations", "data-turbo-track": "reload" %>
<%= stylesheet_link_tag "borders", "data-turbo-track": "reload" %>
<%= stylesheet_link_tag "colors", "data-turbo-track": "reload" %>
<%= stylesheet_link_tag "effects", "data-turbo-track": "reload" %>
<%= stylesheet_link_tag "filters", "data-turbo-track": "reload" %>
<%= stylesheet_link_tag "sizes", "data-turbo-track": "reload" %>
<%= stylesheet_link_tag "transform", "data-turbo-track": "reload" %>
<%= stylesheet_link_tag "transition", "data-turbo-track": "reload" %>
<%= stylesheet_link_tag "typography", "data-turbo-track": "reload" %>
<%= stylesheet_link_tag :app, "data-turbo-track": "reload" %>
<%= stylesheet_link_tag "zutilities", "data-turbo-track": "reload" %>
```