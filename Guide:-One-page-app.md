```ruby
require 'evertils/common'
require "optparse"

note = Evertils::Common::Entity::Note.new
note_title = "A Simple Guide to Using Evertils"

OptionParser.new do |opt|
  opt.on("-c", "--create", "Create a note") do
    body = "This is a simple Tutorial"

    note.create(note_title, body)
  end

  opt.on("-s", "--share", "Share a note") do
    note.share(note_title)
  end

  opt.on("-d", "--delete", "Delete a note") do
    note.expunge(note_title)
  end
end.parse!
```

