# Scope

## Simple scope definition

Datagrid scope as assets source to be queried from the database.
In most cases it is a model class with some default ORM scopes like `order` or `includes`:

``` ruby
class ProjectsGrid
 include Datagrid
 scope { Project.includes(:category) }
end
```

Scope is also used to choose a ORM driver(MongoMapper, Mongoid or ActiveRecord), get wether filters and columns defined below has order.

In some cases you can to change the scope of the fly (version >= 0.6.1):

``` ruby
grid = ProjectsGrid.new(params[:my_grid]) do
  current_user.projects
end

grid.assets # => SELECT * FROM projects WHERE projects.user_id = ? AND &lt;other filter conditions&gt;
``` 

Scope can always be retrieved and redefined at instance level:

``` ruby
grid.scope # => SELECT * FROM projects WHERE projects.user_id = ?

# Reset scope to default class value
grid.scope = grid.class.scope 
```