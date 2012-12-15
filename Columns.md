Defines column that will be used to display data.

Example:
    
``` ruby
  class UserGrid 
    include Datagrid

    scope do
      User.order("users.created_at desc").includes(:group)
    end

    column(:name)
    column(:group, :order => "groups.name") do
      self.group.name
    end
    column(:active, :header => "Activated") do |user|
      !user.disabled
    end

  end
```

Each column will be used to generate data.
In order to create grid that display all users:

``` ruby
  grid = UserGrid.new
  grid.header # => ["Group", "Name", "Disabled"]
  grid.rows   # => [
              #      ["Steve", "Spammers", true],
              #      [ "John", "Spoilers", true],
              #      ["Berry", "Good people", false]
              #    ]
  grid.data   # => Header & Rows

```

## Column value

Column value can be defined by passing a block to <tt>Datagrid.column</tt> method.
If no block given column it is generated automatically by sending column name method to model.

``` ruby
  column(:name) # => asset.name
```

The block could have no arguments(<tt>instance_eval</tt> for each asset will be used). 

``` ruby
  column(:completed) { self.completed? }
```

If you don't like <tt>instance_eval</tt> you can use asset as first argument:

``` ruby
  column(:completed) { |asset| asset.completed? }
```

You can also specify to render the block in the view context (via the :html option) :

``` ruby
  column(:completed, :html => true) { |asset| asset.completed? ? image_tag("green.gif") : image_tag("red.gif") }
  # or do it in partial
  column(:actions, :html => true) { |asset| render :partial => "admin/assets/actions", :object => asset }
```
  
Note that in this case html column won't appear in CSV export.

If you want to have additional html formatting and have column to appear in CSV, you can pass a block as `:html` option (version >= 0.7.0):


``` ruby
  column(:created_at, :html => proc { |date| 
    content_tag(:span, date, :class => "date")}
  ) do |model|
    model.created_at.to_date
  end
```


For the most complicated columns you can also pass datagrid object itself:

``` ruby
  filter(:category) do |value|
    where("category LIKE '%#{value}%'")
  end

  column(:exact_category) do |asset, grid|
    asset.category == grid.category
  end
```

## Ordering

Each column supports the following options that is used to specify SQL to sort data by the given column:

* <tt>:order</tt> - an order SQL that should be used to sort by this column. 
Default: report column name if there is database column with this name. Passing `false` will disable the order for this column.
* <tt>:order_desc</tt> - descending order expression from this column. Default: "#{order} desc".

``` ruby
# Basic use case
column(:group_name, :order => "groups.name") { self.group.name }

# Advanced use case
column(
  :priority, 
  # suppose that models with null priority will be always on bottom
  :order => "priority is not null desc, priority", 
  :order_desc => "prioritty is not null desc, priority desc"
) 
# Disable order
column(:title, :order => false)
```

In order to specify order the following attributes are used for <tt>Datagrid</tt> instance:

* <tt>:order</tt> - column name to sort with as <tt>Symbol</tt>. Default: nil.
* <tt>:descending</tt> - if true descending suffix is added to specified order. Default: false.

``` ruby
  UserGrid.new(:order => :group, :descending => true).assets # => assets ordered by :group column descending
```

## URLs

In order to make your column a link to some page pass `:url` option that should be a block that generates link:

``` ruby
column(:email, :url => proc {|user| "mailto:#{user.email}"})
column(:name, :url => proc {|user| Rails.application.routes.url_helpers.user_path(user) })
```


## Localization

Column header can be specified with <tt>:header</tt> option:

``` ruby
column(:active, :header => "Activated")
```

By default it is generated from column name.
Also you can use localization file if you have multilanguage application.

Example: In order to localize column <tt>:name</tt> in <tt>SimpleReport</tt> 
use the key <tt>datagrid.simple_report.columns.name</tt>
