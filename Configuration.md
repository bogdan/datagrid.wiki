Only one configuration option is available.

It is `date_formats` - used to tell datagrid how to parse date. Multiple formats could be specified. First one is a priority.

```
Datagrid.configure do |config|
  config.date_formats = ["%m/%d/%Y", "%Y-%m-%d"]
end
```