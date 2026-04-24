```# coding 
$ rails g scaffold product name description:text price:decimal{5-2}
$ rails g model cart 
$ rails g controller cart show 
$ rails g model orderable product:belongs_to cart:belongs_to quantity:integer
$ rails db:migrate 
```


# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

* Ruby version

* System dependencies

* Configuration

* Database creation

* Database initialization

* How to run the test suite

* Services (job queues, cache servers, search engines, etc.)

* Deployment instructions

* ...
