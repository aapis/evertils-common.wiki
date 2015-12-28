```ruby
require 'evertils/common'
require "optparse"

note_manager = Evertils::Common::Entity::Note.new
note_title = "A Simple Guide to Using Evertils"

OptionParser.new do |opt|
  opt.on("-c", "--create", "Create a note") do
    body = "This is a simple Tutorial"

    _note = note_manager.create(note_title, body)
    puts _note.inspect
  end

  opt.on("-s", "--share", "Share a note") do
    _note = note_manager.find(note_title)
    _note.share
    puts _note.inspect
  end

  opt.on("-d", "--delete", "Delete a note") do
    _note = note_manager.find(note_title)
    _note.expunge!
  end
end.parse!
```

