## Table of Contents

- [Home](Home)
  - [Usage](#usage)
  - [Core API](#core-api)
- [Plugins](Plugins)
  - [Status Helpers](Plugins#status-helpers)
  - [Context](Plugins#context)
  - [Sentry](Plugins#sentry)
  - [Assertions](Plugins#assertions)
  - [Dry Types](Plugins#dry-types)
  - [Caching](Plugins#caching)
  - [Rescue](Plugins#rescue)

## Usage

### Instantiating command with arguments and options

Each `excom` command can be instantiated with optional arguments and options (named arguments). To specify list of available arguments and options use `.opts` and `.args` class methods. They will also generate corresponding reader methods, which can be overloaded in case you have such need:

```rb
class MyCommand < Excom::Command
  args :foo
  opts :bar, :baz

  def run
    # do something
  end

  def baz
    super || 3
  end
end

c = MyCommand.new(1, bar: 2)
c.foo # => 1
c.bar # => 2
c.baz # => 3
```

### A Note on `args` and `opts` resolution

Since in Ruby calling a method with a Hash as last argument is pretty much the same as calling a method with keyword arguments, sometimes it can bring a confusion: do you want to have a hash as a part of `args`, or are you trying to specify an `opts`?

During instantiation, `Excom::Command` will use following logic: if last argument is a hash, and non all args were specified, all keys of that hash that were not declared as `opts` will go as hash object to `args`:

```rb
class MyCommand < Excom::Command
  args :foo, :bar
  opts :baz
end

command = MyCommand.new(1, baz: 2, bak: 3, bazbak: 4)
command.foo # => 1
command.bar # => {:bak => 3, bazbak: 4}
command.baz # => 2
```

### Arguments/Options overriding

To override arguments or options for an instantiated record, use `#with_args` and `#with_opts` methods. This methods return an unexecuted copy of original command:

```rb
class MyCommand < Excom::Command
  args :foo
  opts :bar
end

c = MyCommand.new
c.foo # => nil
c.bar # => nil
c2 = c.with_args(1).with_opts(bar: 2)
c2.foo # => 1
c2.bar # => 2
c.foo # => nil - remains unchanged
```

### Command Execution

The main purpose of every command is to be executed. When command is executed, it calls `run` method which you should define, and returns `self`. Upon execution command has `status` and optional, yet frequently used `result` which tell you how did execution go. Depending on situation, sometimes you need to set both status and result, sometimes you just need set a result or just status. That is why there are different ways to specify them:

- set both status and result explicitly:

```rb
class MyCommand < Excom::Command
  def run
    result success: 5
  end
end

command = MyCommand.new.execute
command.status # => :success
command.result # => 5
command.success? # => true
```

- set only result (status is inferred):

```rb
class MyCommand < Excom::Command
  def run
    result 5
  end
end

command = MyCommand.new.execute
command.status # => :success
command.result # => 5
command.success? # => true
```

- if result has falsy value, execution status will be considered as failure:

```rb
class MyCommand < Excom::Command
  def run
    result nil
  end
end

command = MyCommand.new.execute
command.status # => :failure
command.result # => nil
command.success? # => false
```

- set only status

```rb
class MyCommand < Excom::Command
  def run
    status :success
  end
end

command = MyCommand.new.execute
command.status # => :success
command.result # => nil
command.success? # => true
```

- if no `status` nor `result` were called, those values are set based on `run` return value:

```rb
class MyCommand < Excom::Command
  def run
    5
  end
end

command = MyCommand.new.execute
command.status # => :success
command.result # => 5
command.success? # => true
```

Keep in mind that by default, unless success aliases are defined (via `.alias_success` method, or via `:status_helpers` plugin), any non-`:success` status will be considered as failed:

```rb
class MyCommand < Excom::Command
  def run
    result ok: 5
  end
end

command = MyCommand.new.execute
command.status # => :ok
command.success? # => false
MyCommand.alias_success :ok
command.success? # => true
```

Sure thing, it's better to call `.alias_success` method in class body during class definition for better readability.

### Execution Delegation

You can use `~` method to delegate execution to another command, adopting both of it's resulting `status` and `result` values:

```rb
class Todos::Create < Excom::Command
  opts :user, :params

  def run
    if (todo = user.todos.create(params))
      result ok: todo.as_json
    else
      result unprocessable_entity: todo.errors
    end
  end
end

module Users
  class Todos::Create < Excom::Command
    use :context
    delegate :user, to: :context

    opts :params

    def run
      ~::Todos::Create.(user: user, params: params)
    end
  end
end
```

## Core API

### Instance Methods

- `execute(*)` - executes a command and returns command itself, thus making possible expressions like
`if command.execute.success?`. Internally, calls `#run` method. May be overloaded by plugins to provide additional options or modified behavior, but should always return command instance itself.

- `executed?` - returns `true` if command has already been executed

- `status` - used as reader and writer. When called with no arguments returns current command `status`. Sets status with provided one if passed. See [Command Execution](#command-execution).

- `result` - used as reader and writer. When called with no arguments returns current command `result`. Otherwise, assigns result according logic described in [Command Execution](#command-execution) section.

- `success?` - returns `true` if command status is `:success` or matches one of success aliases defined by
`.alias_success` class method.

- `failure?` - returns `!success?`

- `failure!` - sets status to failed on, which is `:failure` by default. This value can be changed via
`.fail_with` class method.

- `with_args(*args)` - returns an unexecuted copy of the command with `args` **replaced** by passed `args`

- `with_opts(*opts)` - returns an unexecuted copy of the command with `opts` **merged** with passed `opts`

### ClassMethods

- `.args(*args_list)` - used to specify list of arguments that can be passed for command instantiation. Passing
extra arguments will result in `ArgumentError`. Also defines corresponding reader methods.

- `.opts(*opts_list)` - used to specify a list of options (keyword arguments) that can be passed  for command
instantiation. Passing extra will result in `ArgumentError`, unless it is possible to resolve them
according to args/opts [resolution logic](#a-note-on-args-and-opts-resolution)

- `.alias_success(*aliases)` - used to specify list of statuses that are treated as successful

- `.fail_with(status)` - used to specify status which will be assigned when command's execution fails
(e.g. by resolving `#result` method call, or via `#failure!` method call). Defaults to `:failure`

- `.call(*args)` - instantiates a command with `args` and executes it immediately:
```rb
command = MyCommand.(:foo, bar: :baz) # => is the same as:
# command = MyCommand.new(:foo, bar: :baz).execute
```

- `[](*args)` - instantiates a service with `args`, executes it and returns it's execution result:
```rb
result = MyCommand[:foo, bar: :baz] # => is the same as
# result = MyCommand.new(:foo, bar: :baz).execute.result
```