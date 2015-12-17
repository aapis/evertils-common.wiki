Simple queries are wrappers for some commonly used functions.

**Note**: requires evertils-common 0.2.0.

## Examples

```ruby
require 'evertils/common'

query = Evertils::Common::Queries::Simple.new

# get a list of all your notebooks
query.notebooks

# get a list of all tags
query.tags

# get all notes within a notebook
query.notes_by_notebook('Test Notebook Name')

# create and delete notes
title = "A note worth testing"
query.create_note(title, body, notebook_name, attachment, shared, created_on)
query.destroy_note("A note worth testing")

# check to see if you're rate limited
query.poll
```