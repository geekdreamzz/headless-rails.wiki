# Welcome to headless-rails!

Headless Rails is a modern headless CMS. It's a Ruby on Rails engine (Version 7+ with import maps) designed to build websites with modern UI/UX, manage data collections, build communities, and automate REST APIs & GraphQL. Headless Rails is the ultimate tool to rapidly build web apps.

## Getting Started

Install headless-rails or add the gem to your Gemfile

`gem install headless-rails`

Install CSS & javascript assets

`rake rails_components:copy_assets`

Add this to application.html.erb or whatever layout you're using. Change syntax according to your templating language.

`<%= stylesheet_link_tag "rails_components", "data-turbo-track": "reload" %>`

Add this to your importmap.rb file

`pin_all_from "app/javascript/rails_components", under: "rails_components"`

Add this import into your javascript/application.js

`import "rails_components"`

Everything should be installed and ready to go!

## Usage Examples

TBD







