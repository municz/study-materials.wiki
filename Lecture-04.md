## What is Ruby On Rails?
Ruby On Rails (or just Rails) is a web framework written in Ruby. It was started by David Heinemeier Hansson (a.k.a. DHH) in during his work on the famous 37signals' application&nbsp;&ndash;&nbsp;project management tool [Basecamp](http://basecamphq.com/). The code from Basecamp was extracted for further development of other products in 37signals, and along with that it was also released as open-source under [MIT License](http://en.wikipedia.org/wiki/MIT_License) in July 2004.

Rails is designed to help developers in programming web application in their daily job. The core of Rails is based on some common assumptions about what each developer needs for doing their job. It means writing less code and avoiding wasting of time. Instead of spending time on many unimportant things, a developer can more focus on more important ones such as designing and developing required features of an application.

Rails offers "the best way" how to do some things. This approach is encouraged many ways inside the framework such as an architecture, a way of work, generators of code, a directory structure and so on. This is called _The Rails way_ and is strongly opinionated. On the other hand it offers effective and rapid development.

### Rails philosophy
Rails guides several principles:

* **[Don't Repeat Yourself](http://en.wikipedia.org/wiki/Don't_repeat_yourself) (DRY)**&nbsp;&ndash;&nbsp;Writing the same code over and over is just wasting of time
* **[Convention over configuration](http://en.wikipedia.org/wiki/Convention_over_configuration) (CoC)**&nbsp;&ndash;&nbsp;There are some assumptions about a developer want to do how (s)he is going to do it rather than specifying every little thing in configuration somewhere.
* **[REST](http://en.wikipedia.org/wiki/Representational_state_transfer) (Representational State Transfer)**&nbsp;&ndash;&nbsp;An pattern for organizing an web application around resource and standard HTTP verbs.

## Rails Architecture
Ruby on Rails is based on the [model-view-controller](http://en.wikipedia.org/wiki/Model–view–controller) (MVC) architecture and it provides the core foundation for a Rails' application. It seperates the whole application to three main parts which are logically different. In Rails, those important parts are kept in a specify directory structure inside _app_ directory in the main project directory. This directory are also kept other important things such as _JavaScript files_, _Cascading Style Sheets (CSS)_, _images_ and so on, which are not a part of MVC paradigm but they also have the same importance. 

The basic structure of _app_ directory is the following:

    app
       assets
       controllers
       helpers
       mailers
       models
       views

* **Models** define _domain logic_&nbsp;&ndash;&nbsp;interaction with records stored in tables to retrieve and set information to them. The part of domain logic are many things such as validations or actions to perform on the data.
* **Controllers** interact with models which are called by methods. The models can return a single object of a given model or collection of these object of a given model. Those objects are made available to the view through instance variables.
* **Views** display the information gathered by the controller through instance variables. The templates and layouts use by default a templating language is _Embedded Ruby (ERB)_.
* **Assets** is for storing static assets of the application, such as _JavaScript files_, _Cascading Style Sheets (CSS)_, _images_.
* **Helpers** are a place for Ruby modules providing helper methods for just the views. These helpers can help keeping code in views readable and easier for maintenance and they can be also reusable on the other place.
* **Mailers** are a place for classes dealing with sending emails.

### The Components of Rails
Rails is composed of individual components. Those components are packed to many parts called _Railties_, such as _Active Support_, _Active Records_, _Action Pack_ or _Action Mailer_. On the following diagram is showed the whole Rails architecture composed of all main components:

![Rails 3.1 architecture](images/rails-architecture.png)

In the following table is briefly explained each mentioned component:

<table>
  <tbody>
    <tr>
      <td><strong>Action&nbsp;Pack&nbsp;[VC]</strong></td>
      <td>
        contains <i>Action Controller</i>, <i>Action View</i> and <i>Action Dispatch</i> components.
      </td>
    </tr>
    <tr>
      <td><strong>Action&nbsp;Dispatch&nbsp;[C]</strong></td>
      <td>
        handles incoming requests and dispatcher them to the application any other Rack application (<i>Rails Engine</i>, <i>Sinatra</i> and so on).
      </td>
    </tr>
    <tr>
      <td><strong>Action&nbsp;Controller&nbsp;[C]</strong></td>
      <td>
        processes incoming requests, extracts parameters, and dispatches them to the given action. It also cares about session management, template rendering and redirects to another controller or own action in the controller.
      </td>
    </tr>
    <tr>
      <td><strong>Action&nbsp;View&nbsp;[V]</strong></td>
      <td>
        manages rendering templates, including nested and partial templates. The default templating language is <i>Embedded Ruby</i> (ERB).
      </td>
    </tr>
    <tr>
      <td><strong>Action&nbsp;Mailer</strong></td>
      <td>
       is a framework for receiving and processing incoming emails and sending emails&nbsp;&ndash;&nbsp;multipart html plain with attachments.
      </td>
    </tr>
    <tr>
      <td><strong>Active&nbsp;Model&nbsp;[M]</strong></td>
      <td>
provides a defined interface between <i>Action Pack</i>'s parts and object-data mapping (ORM&nbsp;&ndash;&nbsp;object-relationship mapping, ODM&nbsp;&ndash;&nbsp;object-document mapping) libraries such as <i>Active Record</i>, <i>DataMapper</i>, <i>CouchREST</i>, <i>Mongoid</i> and so on.
      </td>
    </tr>
    <tr>
      <td><strong>Active&nbsp;Record&nbsp;[M]</strong></td>
      <td>
      is a default object-relationship mapping based on <i>Active Model</i>. It provides basic <i>CRUD (Create-Read-Update-Destroy)</i> operations, advanced finding capabilities relating models to one another, migrations and other capabilities.
      </td>
    </tr>
    <tr>
      <td><strong>Active&nbsp;Resource&nbsp;[M]</strong></td>
      <td>
       is for managing the connection between business objects and <i>RESTful web services</i> based on <i>CRUD</i> semantics.
      </td>
    </tr>
    <tr>
      <td><strong>Active&nbsp;Support</strong></td>
      <td>
        provides Ruby language extensions, utilities and other stuff, used by other components
      </td>
    </tr>
    <tr>
      <td><strong>Railties</strong></td>
      <td>
       is the core Rails code and glues each components and other part such as plugins together.
      </td>
    </tr>
  </tbody>
</table>

## Rails Application
Before creating a first application in Ruby On Rails it is needed to have installed the following dependencies:

* Ruby 1.8.7 and later (for Rails 3.1 is recommended to use Ruby 1.9.2)
* RubyGems (built in Ruby since 1.9.x)
* Ruby on Rails&nbsp;&ndash;&nbsp;`gem install rails`

Rails has a command line tool for wide usage. This critical part of usage for each Rails developer and their everyday job. There is a guide [A Guide to The Rails Command Line](http://guides.rubyonrails.org/command_line.html) on the official page explained things more deeply.

To generate application, is needed to enter the following command to a terminal:

    rails new new_application

It creates a basic application skeleton. The following table (taken from [Getting Started with Rails](http://guides.rubyonrails.org/getting_started.html) and edited) briefly explains an each part:

<table>
	<tr>
		<th>File&nbsp;/&nbsp;Folder</th>
		<th>Purpose</th>
	</tr>
	<tr>
		<td>Gemfile</td>
		<td>This file allows to specify what gem dependencies are needed for a Rails application.</td>
	</tr>
	<tr>
		<td><span class="caps">README</span></td>
		<td>This is a brief instruction manual for the application.</td>
	</tr>
	<tr>
		<td>Rakefile</td>
		<td>This file locates and loads tasks that can be run from the command line. The task definitions are defined throughout the components of Rails. Rather than changing Rakefile, own tasks should be added to the lib/tasks directory of the application.</td>
	</tr>
	<tr>
		<td>app/</td>
		<td>Contains the controllers, models, views and assets for the application.</td>
	</tr>
	<tr>
		<td>config/</td>
		<td>Configure your application&#8217;s runtime rules, routes, database, and more.</td>
	</tr>
	<tr>
		<td>config.ru</td>
		<td>Rack configuration for Rack based servers used to start the application.</td>
	</tr>
	<tr>
		<td>db/</td>
		<td>Shows the current database schema, as well as the database migrations.</td>
	</tr>
	<tr>
		<td>doc/</td>
		<td>In-depth documentation for the application.</td>
	</tr>
	<tr>
		<td>lib/</td>
		<td>Extended modules for the application</td>
	</tr>
	<tr>
		<td>log/</td>
		<td>Application log files</td>
	</tr>
	<tr>
		<td>public/</td>
		<td>The only folder seen to the world as-is. Contains the static files and compiled assets.</td>
	</tr>
	<tr>
		<td>script/</td>
		<td>Contains the rails script that starts the application and can contain other scripts used to deploy or run the application.</td>
	</tr>
	<tr>
		<td>test/</td>
		<td>Unit tests, fixtures, and other test apparatus</td>
	</tr>
	<tr>
		<td>tmp/</td>
		<td>Temporary files</td>
	</tr>
	<tr>
		<td>vendor/</td>
		<td>A place for all third-party code. In a typical Rails application, this includes Ruby Gems, the Rails source code (if it is included) and plugins containing additional prepackaged functionality.</td>
	</tr>
</table>


[Configuring Rails Applications](http://guides.rubyonrails.org/configuring.html)

### Configuration a database

```yaml
development:
  adapter: sqlite3
  database: db/development.sqlite3
  pool: 5
  timeout: 5000

test:
  adapter: sqlite3
  database: db/test.sqlite3
  pool: 5
  timeout: 5000

production:
  adapter: sqlite3
  database: db/production.sqlite3
  pool: 5
  timeout: 5000
```

### Dependencies
Rails for the dependency management uses [Bundler](http://gembundler.com). When 

```ruby
source 'http://rubygems.org'

gem 'rails', '3.1.1'

gem 'sqlite3'

group :assets do
  gem 'sass-rails',   '~> 3.1.4'
  gem 'coffee-rails', '~> 3.1.1'
  gem 'uglifier',     '>= 1.0.3'
end

gem 'jquery-rails'

group :test do
  gem 'turn', require: false
end
```

### Model

### Controller

### View 
