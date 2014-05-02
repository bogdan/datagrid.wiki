## Description

The most easy way to start with datagrid frontend is using the generator.

``` sh
rails generate datagrid:scaffold <model in plural> # e.g. users
```

This will build controller, view, route and add [built-in CSS](https://github.com/bogdan/datagrid/blob/master/app/assets/stylesheets/datagrid.css.sass). 

Datagrid includes helpers and form builder for easy front end generation.
If you need to build full featured custom GUI you should create your templates manually with the help of [[Columns]] API.


## Controller and Routing

Grids in most cases implement `index` of a Rails REST resources. It is the only one action you need to display grid:

``` ruby
resources :models, :only => [:index]
```

In this case `GET` method should be always used in a form. And controller will look damn simple:

``` ruby
class ModelsController < ApplicationController
  def index
    @grid = ModelsGrid.new(params[:my_report])
    @assets = @grid.assets.page(params[:page]) # See pagination section
  end
end
```

## Form builder


### Basic method (version >= 0.8.2)

Use datagrid built-in partial:

``` haml
= datagrid_form_for @grid, :url => report_path, :other_form_for_option => value
```

`datagrid_form_for` supports the same options as Rails `form_for` helper.

### Advanced method

In order to create a form you can use all set of rails built-in tools.
In addition Datagrid provides you magic helper to generate input/select for corresponding filter type:

(haml for readability)


``` haml
- form_for UserGrid.new, :html => {:method => :get} do |form|
  %div
    = f.datagrid_label :name
    = f.datagrid_filter :name        # => <input name="grid[name]" type="text"/>

  %div
    = f.datagrid_label :category_id
    = f.datagrid_filter :category_id # => <select name="grid[category_id]">....</select>
```

The easiest way to create a report form:

``` haml
- form_for @report, :html => {:method => :get} do |f|
  - @report.filters.each do |filter|
    %div
      = f.datagrid_label filter
      = f.datagrid_filter filter
  = f.submit
```


If `datagrid_filter` doesn't provide enough flexibility, default rails helpers can do the job:

``` haml
  %div
    = f.label :name
    = f.text_field :name

```


See also localization section of [[Filters]]


## Datagrid table

There is a simple helper set of helpers that allows you display report.
The most common way of doing it is (require any pagination gem, [will\_paginate](https://github.com/mislav/will_paginate) gem is used as an example):

``` haml
%div== Total #{@assets.total}
= datagrid_table(@report, @assets)
= will_paginate @assets
```

Supported options:

* `:html` - hash of attributes for `<table>` tag 
* `:order` - If false do not generate ordering controlls. Default: `true`.
* `:columns` - Array of column names to display. Used in case when same grid class is used in different places and needs different columns. Default: all defined columns. (version >= 0.6.3)



This will create generic table from paginated `assets` with all defined columns and sorting controlls.

See also Localization section of [[Columns]]


## Pagination

### Datagrid is abstract from pagination.

It has only one pagination-sensitive helper: `datagrid_table`.

In order to avoid pagination dependency, do the following in your controllers:

``` ruby
@grid = MyGrid.new(params[:grid])
# WillPaginate
@assets = @grid.assets.paginate(:page => params[:page], :per_page => 20)
# Kaminari
@assets = @grid.assets.page(params[:page]).per(10)
# OMG paginate
@assets = @grid.assets.paginate_to_the_max
```

And then render paginated collection:

``` erb
<%= datagrid_table(@grid, @assets, options) %>
```

## Modifying built-in partials

If You need serious customization of datagrid helpers and all customization options doesn't help, you can customize datagrid internal views by running:

``` sh
rake datagrid:copy_partials
```

This will create the following files in your rails root directory:

```
app/views/datagrid
├── _form.html.erb (version >= 0.8.2)
├── _head.html.erb
├── _order_for.html.erb
├── _row.html.erb
└── _table.html.erb
```

Now You are able to customize whatever You want.

## CSV export


In order to support it extend your controller to handle csv response format:

``` ruby
class UsersController < ApplicationController
 
  def index
    @grid = UsersGrid.new(params[:users_grid])
    respond_to do |f|
      f.html do
        @assets = @grid.assets.page(params[:page])
      end
      f.csv do
        send_data @grid.to_csv, 
          type: "text/csv", 
          disposition: 'inline', 
          filename: "grid-#{Time.now.to_s}.csv"
      end
    end
  end
end
```

Now place the button in the interface like:

``` ruby
link_to "Get CSV", url_for(format: 'csv')
```

## Localization

Here are all datagrid custom localization keys that you can overwrite at application level:

https://github.com/bogdan/datagrid/blob/master/lib/datagrid/locale/en.yml