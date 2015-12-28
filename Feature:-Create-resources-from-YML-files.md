See [this gist](https://gist.github.com/aapis/d55be9a7629a484116f8) for required fields within each YML file type.

**Note**: requires evertils-common 0.2.0.

```ruby
require 'evertils-common'

# instantiate the library and connect to your Evernote account
evertils = Evertils::Common::Query::Simple.new

# create a new note from a stack
evertils.create_note_from('/path/to/note.yml')

# create a stack, complete with child notebooks, from a YML schema file
evertils.create_stack_from('/path/to/stack.yml')

# create a notebook from a YML schema file
evertils.create_notebooks_from('/path/to/notebook.yml')
```