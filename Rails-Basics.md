# Overview of how rails works
The main pieces of rails are the Database, the Router, the Controllers, the Models, and the Views

## The Database
Rails handles the majority of interacting with the database, the only things you need to worry about are the migrations.
Here is an example migration: 
```ruby
class CreateProjects < ActiveRecord::Migration[5.0]
  def change
    create_table :projects do |t|
      t.string :title #creates title column in table that is a string
      t.text :description #creates description column in table that is a text (like string but accepts longer inputs)
      t.integer :points #creates points column in table that is an integer

      t.timestamps #creates created_at and updated_at columns in table that are automatically handled by rails
    end
  end
end
```

This creates a table called projects that has title, description, points, created_at, and updated_at columns.

## The Model
The model is the connection between the database and the rest of your application. It often doesn't need many methods and can be completely empty. This is also where you tell the application that one model has a relationship with another model, usually either `has_many` or `belongs_to`. Example model:

```
class Project < ApplicationRecord
  belongs_to :user #this assumes the Projects table has a user_id field
end
```

This allows you to do many cool things like:

1. `Project.all` queries database and returns all projects
2. `Project.find(1)` queries the database and returns project with id == 1