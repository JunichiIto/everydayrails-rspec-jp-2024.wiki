## Using the latest environments

everydayrails-rspec-jp-2024 uses:

- Rails 7.1
- RSpec Rails 6.1
- Ruby 3.3

The additional gems are also updated to the latest versions as of January 2024.

- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/blob/47ef50bcec0d28a5dc252721c77cdbfc45cc24be/Gemfile.lock

The sample app was born by `rails new everydayrails-rspec-jp-2024` with Rails 7.1. (not using `rails app:update` from previous versions)

- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/commit/d9c372232e5279126ca2b0f0a7fb5af5c0ada534

## Using Active Storage

everydayrails-rspec-jp-2024 uses Active Storage instead of Paperclip.

- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/blob/47ef50bcec0d28a5dc252721c77cdbfc45cc24be/app/models/note.rb#L13
- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/blob/47ef50bcec0d28a5dc252721c77cdbfc45cc24be/spec/factories/notes.rb#L9
- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/blob/47ef50bcec0d28a5dc252721c77cdbfc45cc24be/spec/rails_helper.rb#L71-L76

## Using Hotwire and importmap-rails
everydayrails-rspec-jp-2024 uses Hotwire to implement task complete checkbox.

- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/blob/47ef50bcec0d28a5dc252721c77cdbfc45cc24be/app/javascript/controllers/task_controller.js
- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/blob/47ef50bcec0d28a5dc252721c77cdbfc45cc24be/app/views/tasks/_completed.html.erb
- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/blob/47ef50bcec0d28a5dc252721c77cdbfc45cc24be/app/views/tasks/toggle.turbo_stream.erb

JavaScript modules are imported via importmap-rails.

- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/blob/47ef50bcec0d28a5dc252721c77cdbfc45cc24be/config/importmap.rb

## Using Bootstrap 5 via CDN
everydayrails-rspec-jp-2024 uses Bootstrap 5 via CDN.

- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/blob/47ef50bcec0d28a5dc252721c77cdbfc45cc24be/app/views/layouts/application.html.erb#L9-L11

## Using letter_opener_web
everydayrails-rspec-jp-2024 uses letter_opener_web, so you can browse sent emails in web UI.

- https://github.com/JunichiIto/everydayrails-rspec-jp-2024/blob/47ef50bcec0d28a5dc252721c77cdbfc45cc24be/config/environments/development.rb#L78