## Table of Contents

- [Status Helpers](#status-helpers)
- [Context](#context)
- [Sentry](#sentry)
- [Assertions](#assertions)
- [Dry Types](#dry-types)
- [Caching](#caching)
- [Rescue](#rescue)

Excom is built with extensions in mind. Even core functionality is organized in plugins that are
used in base `Excom::Command` class. Bellow you can read about optional functionality that is shipped with `Excom`.

## Status Helpers

Allows you to define helper methods used to immediately and explicitly assign command execution status and, optionally, result. Also allow you to define success aliases.

### Usage

```rb
class Todos::Update < Excom::Command
  use :status_helpers, success: [:ok], failure: [:unprocessable_entity]
  args :todo, :params

  def run
    if todo.update(params)
      ok todo.as_json
    else
      unprocessable_entity todo.errors
    end
  end
end

command = Todos::Update.new(todo, params)
# in case of valid params:
command.execute.success? # => true
command.status # => :ok
command.result # => {'id' => 1, ...}
```

To use globally:

```rb
Excom::Command.use :status_helpers,
  success: [:ok, :no_content],
  failure: [:anuathorized, :unprocessable_entity]
```

## Context

Allows you to set an execution context for the duration of a block that will be available to any command that uses this plugin via `context` method.

### Usage

To provide a context, use `Excom.with_context` method:

```rb
# application_controller.rb
around_action :with_context

def with_context
  Excom.with_context(user: current_user) do
    yield
  end
end
```

And use context in your commands:

```rb
class Posts::Archive < Excom::Command
  use :context
  args :post

  def run
    post.update(archived: true, archived_by: context[:user])
  end
end
```

you can also set a local context for instantiated command:

```
command = Posts::Archive.new(post)
command.context # => nil
command_with_user = command.with_context(user: admin)
command_with_user.context # => {:user => <User record>}
# previous command remains untouched:
command.context # => nil
```

To use globally:

```rb
Excom::Command.use :context
```

It is generally recommended to use [`Hashie::Mash`](https://github.com/intridea/hashie#mash) object as context for convenient access to it's content.

### API

#### Excom Methods

`Excom.with_context(context, &block)` - sets command execution `context` for the duration of the block. If within that block `Excom.with_context` is called again, new context will be merged into previous one, if latter responds to `:merge`. Otherwise, new context replaces previous (for the duration of the block).

#### Instance Methods

- `context` - returns current execution context assigned by `Excom.with_context` method. If command has `local_context` defined (via `with_context` method), will return local context merged into global context, if possible.

- `with_context(context)` - returns unexecuted copy of a command with `local_context` defined as passed `context`.

## Sentry

This plugin allows you to define sentry logic that will allow or deny command's execution or other related checks. This logic can be defined inline in command classes or in dedicated Sentry classes. Much like [pundit](https://github.com/elabs/pundit) Policies, but more. Where pundit governs only authorization logic, Excom's Sentries can deny execution with any reason you find appropriate.

### Usage

```rb
class Posts::Destroy < Excom::Command
  use :context
  use :sentry, delegate: [:context]
  args :post

  def run
    post.destroy
  end

  sentry do
    deny_with :unauthorized

    def execute?
      # only author can destroy a post
      post.author_id == context[:current_user].id
    end

    deny_with :unprocessable_entity do
      def execute?
        # disallow to destroy posts that are older than 1 hour
        (post.created_at + 1.hour).past?
      end
    end
  end
end
```

The same with dedicated Sentry class:

```rb
class Posts::DestroySentry < Excom::Sentry
  deny_with :unauthorized

  def execute?
    # only author can destroy a post
    post.author_id == context[:user].id
  end

  deny_with :unprocessable_entity do
    def execute?
      # disallow to destroy posts that are older than 1 hour
      (post.created_at + 1.hour).past?
    end
  end
end
```

And then you may have:
```rb
command = Posts::Destroy.new(post)

# if post doesn't belong to a user in context you will get:
command.execute.success? # => false
command.status # => :unauthorized

# if post is too old you will get:
command.execute.success? # => false
command.status # => :unprocessable_entity
```

Your command object in this case also gets helper methods according to sentry definitions, for example:

```rb
command.can?(:execute) # => false
command.why_cant(:execute) # => :unauthorized
```

All sentry's public methods ending with `?` can be used for such checks.

It is highly recommended to use this plugin together with `:context` plugin.

### Reusing Sentries and Serialization

`Excom::Sentry` has `#sentry` instance method that can be used to instantiate a sentry object of other sentry class to reuse it's checks. This method accepts class or a symbol/string. In case of string/symbol class is inferred according to convention:

```rb
module Posts
  class ShowSentry < Excom::Sentry
    allow :execute

    def update?
      sentry(:update).execute? # same as Posts::UpdatePoilicy.new(command).execute?
    end

    def something_else?
      sentry(SomethingElseSentry).execute # instantiates SomethingElseSentry object
    end
  end
end
```

`Excom::Sentry` also has `#to_hash` instance methods that will perform checks for all public methods ending with `?` and will return result hash:

```rb
class Posts::ShowSentry < Excom::Sentry
  allow :execute

  def update?
    sentry(:update).execute?
  end

  def destroy?
    sentry(:destroy).execute?
  end
end

# ...
command = Posts::Show.new(post)
command.sentry.to_hash # => {
#   "execute" => true,
#   "update" => true,
#   "destroy" => false
# }
```

### API

#### Plugin Options

- `:class` - used to set sentry class for a command when plugin is used. Accepts sentry class itself or a string:
```rb
class MyCommand < Excom::Command
  use :sentry, class: MySentry
  # or:
  # use :sentry, class: 'MySentry'
end
```
- `:delegate` - allows you to specify list of methods that should be delegated by sentry to command. Note that command's `args` and `opts` reader methods are automatically delegated

#### Instance Methods

- `can?(action)` - returns `true` if `action` is permitted by sentry. Returns `false` otherwise

- `why_cant(action)` - returns sentry denial reason for that action. If action is permitted, returns `nil`.

- `sentry` - returns Sentry instance

#### Class Methods

- sentry_class(klass) - can be used to set sentry class for a command that has been inherited from base command with specific sentry set:

```rb
class BaseCommand < Excom::Command
  use :sentry, class: 'BaseSentry'
end

class ChildCommand < BaseCommand
  sentry_class 'OtherSentry'
end
```

### Sentry API

#### Instance Methods

- `denial_reason(action)` - returns denial reason for a given action. Returns `nil` if action is allowed

- `sentry(klass)` - returns a sentry object of other Sentry class. `klass` can be Class, String or Symbol. See [Reusing Sentries](#reusing-sentries-and-serialization) section.

- `to_hash` - returns a hash with keys corresponding to action names and values to result of allowance checks for this actions. See [Serialization](#reusing-sentries-and-serialization) section.

#### Class Methods

- `deny_with(reason)` - sets the denial reason with which all actions with failed checks will be denied. **If block is given**, sets passed denial reason only to action checks declared within this block. See [Usage](#usage-2) for example.

- `allow(*actions)` - allows all specified actions

- `deny(*actions, with: nil)` - denies all specified actions. If `with` is not nil, denies them with specified reason.

## Assertions

Provides `assert` method that can be used for different logic checks during command execution

### Usage

```rb
class MyCommand < Excom::Command
  use :assertions
  args :foo

  def run
    result foo * 2
    assert { foo > 4 }
  end
end

command = MyCommand.new(2)
command.execute.success? # => false
command.status # => :failure
```

To use globally:

```rb
Excom::Command.use :assertions
```

### API

#### Instance Methods

- `assert(fail_with: self.fail_with, &block)` - yields a block. If block returns falsy value, fails with specified status, if present, or default failure status. If block passes, sets status to `:success` unless it was already set

## Dry Types

Allows you to use [dry-types](http://dry-rb.org/gems/dry-types/) attributes instead of default arguments and options. On initialization command attributes are stored as instance of descendant of `Dry::Struct` class.
Note that in case of using this plugin methods `.args`, `.opts`, `#with_args`, `#with_opts` are unavailable. In case `sentry` plugin is also used, all attribute readers are delegated to sentry as well, just like in case of default `args` and `opts`.

### Usage

```rb
class MyCommand < Excom::Command
  use :dry_types

  constructor_type :schema

  attribute :name, Types::Strict::String.default('John Doe')
  attribute :age, Types::Strict::Int

  def run
    "#{name}, age #{age}"
  end
end
```

To use globally:

```rb
Excom::Command.use :dry_types
```

### API

#### Class Methods

- `constructor_type(type)` - delegates to `Dry::Struct.constructor_type`. See [Constructor Types](http://dry-rb.org/gems/dry-struct/#constructor-types) for details.

- `attribute(name, type)` - delegates to `Dry::Struct.attribute`. See [Dry Struct documentation](http://dry-rb.org/gems/dry-struct/) for details.

#### Instance Methods

- `attributes` - returns `Dry::Struct` instance that represents command attributes.

- `with_attributes(attrs)` - returns an unexecuted copy of the command with attributes that have passed `attrs` merged into.

## Caching

Simple plugin that will prevent re-execution of command if it already has been executed, and will immediately return result.

### Usage

```rb
class MyCommand < Excom::Command
  use :caching

  def run
    result some_heavy_calculations
  end
end

command = MyCommand.new
command.execute # runs some heavy calculations
command.execute # does not run some heavy calculations
```

**NOTE:** If command is executed with a block, it will always be executed:

```rb
class MyCommand < Excom::Command
  use :caching

  def run
    yield 2
  end
end

command = MyCommand.new
command.execute{ |n| n + 2 }.result # => 4
command.execute{ |n| n + 3 }.result # => 5
```

## Rescue

Provides `:rescue` execution option. If set to `true`, any error occurred during command execution will not be raised outside.

### Usage

```rb
class MyCommand < Excom::Command
  use :rescue

  def run
    fail RuntimeError, 'oops'
  end
end

command = MyCommand.new.execute(rescue: true)
command.success? # => false
command.error? # => true
command.status # => :error
command.error # => #<RuntimeError: oops>
```

### API

#### Instance Methods

- `error` - returns error instance that was rescued during execution

- `error?` - returns `true` if command's execution ended up with rescued exception.