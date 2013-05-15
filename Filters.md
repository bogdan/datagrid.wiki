Defines the accessible attribute that is used to filter
scope by the specified value with specified code.

Example:
    
``` ruby
  class UserGrid 
    include Datagrid

    scope do
      User.order("users.created_at desc")
    end

    filter(:name)
    filter(:posts_count, :integer) do |value|
      self.where(["posts_count >= ?", value])
    end

  end
```

Each filter becomes grid attribute.
In order to create grid that display all users with name 'John' that have more than zero posts:

``` ruby
  grid = UserGrid.new(:posts_count => 1, :name => "John")
  grid.assets # SELECT * FROM users WHERE users.posts_count > 1 AND name = 'John'
```

Important! Take care about non-breaking the filter chain and force objects loading in filter.
The filter block should always return corresponding chainable ORM object (e.g.<tt>ActiveRecord::Relation</tt>) rather than <tt>Array</tt>

## Filter block

Filter block should have at least one argument that represents a value assigned to grid object attribute, as an example above. If no block given filter is generated automatically as simple select by filter name from scope.

Optionally you can pass a scope as second argument and datagrid object as third argument. (from Datagrid >= 0.6.1) 

``` ruby
# this is the default
filter(:name, :string) # {|value| where(:name => value}
# alternative default when filter has same name as search scope (version >= 0.6.3)
filter(:limit, :integer) # {|value| limit(value) } 
# easy use case:
filter(:name, :string) {|value| where("name ilike '%#{value}%'")}
# use case without `instance_eval`
filter(:name, :string) {|value, scope| scope.where("name ilike '%#{value}%'")}
# very advanced use case
filter(:predicate, :enum, :select => ["like", "ilike"]) {|value| scoped } #dummy filter
filter(:name, :string) {|value, scope, grid| scope.where("name #{grid.predicate} '%#{value}%'")}
```
## Filter types

Filter does types conversion automatically.
The following filter types are supported:

* <tt>:default</tt> (default) - leave value as is
* <tt>:date</tt> - converts value to date using date parser
  * Has option <tt>:range</tt> - allows filter to accept a date range(version >= 0.7.0).
  * You are able to customize a date format. See [[[Configuration]]] for more info (version >= 0.8.2)
* <tt>:enum</tt> - designed to be collection select. Additional options for easy form generation:
  * Has required option <tt>:select</tt> - collection of values to match against.
* <tt>:boolean</tt> - converts value to true or false depending on whether it looks truly or not
* <tt>:integer</tt> - converts given value to integer.
  * Has option <tt>:range</tt> - allows filter to accept an integer range (version >= 0.7.0).
* <tt>:float</tt> - converts given value to float (version >= 0.6.1).
* <tt>:eboolean</tt> - subtype of enum filter that provides select of "Yes", "No" and "Any". Could be useful. [Localization example (version >= 0.6.3)](https://gist.github.com/3038557).
* <tt>:string</tt>
  
## Filter options

Options that could be passed to any filter type:

* <tt>:header</tt> - human readable name of the filter. Default: generated from the filter name.
* <tt>:default</tt> - default value of the filter. Default: nil.
* <tt>:multiple</tt> - if true multiple values can be assigned to this filter. Default: false.
* <tt>:allow_nil</tt> - determines if filter should be called if filter value is nil. Default: false.
* <tt>:allow_blank</tt> - determines if filter should be called if filter value is #blank?. Default: false.

## Range filters

**Deprecated from version 0.7.0. Use `:range => true` filter option instead.**

In order to simplify the job - there are two helpers available `integer_range_filters` and `date_range_filters`. You can use them to define from and to filters at the same time:

``` ruby
integer_range_filters(:comments_count, {:header => "Comments greater than", :default => 0}, {:header => "Comments less then"})
```

2nd and 3rd arguments are options to pass for corresponding filter. 



## Localization

Filter label in the form can be specified with <tt>:header</tt> option.

```ruby
filter(:created_at, :date, :header => "Creation date")
```

By default it is generated from filter name.
Also you can use localization file if you have multilanguage application.

Example: In order to localize filter <tt>:group_name</tt> in <tt>SimpleReport</tt> 
use the key <tt>datagrid.simple_report.filters.group_name</tt>