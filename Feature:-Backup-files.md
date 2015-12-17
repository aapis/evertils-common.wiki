Backup files to Evernote.  Admittedly, it's not the best file management system (because it literally is not a file management system), but this makes it easy to do that if you were so inclined.

**Note**: requires evertils-common 0.2.8.

```ruby
require 'evertils/common'

backup = Evertils::Common::Queries::Backup.new

backup.files('/path/to/test1.yml', '/path/to/another/file.txt', /path/to/test3.yml')
```