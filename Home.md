# Welcome to the chef-debug wiki!

## Description

The Chef Zero shell can be used for debugging Chef code. This cookbook automatically provides the initial configurations necessary to get the shell running on Linux-based and Windows-based virtual machines to be used in reproducible/repeatable environment.

## Calling the Coden
In Linux, to run the chef-zero shell as a daemon, run the bash command in root:
```ruby
  debug.sh
```

In Linux, to see if the chef-zero shell is running as a daemon in the background:
```ruby
  ps aux | grep chef
```

In Linux, to stop the chef-zero shell daemon, run the command:
```ruby
  stop_debug.sh
```

In Windows, to run the chef-zero shell in the background, run the batch command:
```ruby
  debug.ps1
```

In Windows, to stop the chef-zero shell, close the command prompt (optional: run the command):
```ruby
  stop_debug.ps1
```