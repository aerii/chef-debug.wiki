# Welcome to the chef-debug wiki!

## Description

The Chef Zero shell can be used for debugging Chef code. This cookbook automatically provides the initial configurations necessary to get the shell running on Linux-based and Windows-based virtual machines to be used in reproducible/repeatable environment.

## Calling the Code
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

# Configurations

## `knife.rb`
The file is used to specify the chef-repo-specific configuration details for knife.

## `client.rb`
The file is used to specify the configuration details for the chef-client.

## `debug.sh`
In Linux, the bash file to initiate the debugging shell.

## `stop_debug.sh`
In Linux, the bash file to terminate the running debugging shell.

## `debug.ps1`
In Windows, the powershell file to initiate the debugging shell.

## `stop_debug.ps1`
In Windows, the powershell file to terminate the running debugging shell.

## `debug.rb`
The recipe is used to determine the virtual machine's platform and has some test debugging code.

## `debug_rhel.rb`
The recipe is customized for running the debugging shell for Linux-based platforms.

## `debug_windows.rb`
The recipe is customized for running the debugging shell for Windows-based platforms.

# Node Settings
```text
To turn on or off debugging (default is false):
  - node["chef_debug"]["debug"]["enabled"] = true/false

Default settings for nodes:
  - default["chef_debug"]["debug"]["service_name"] = 'chef-zero'
  - default["chef_debug"]["debug"]["log_level"] = ':info'
  - default["chef_debug"]["debug"]["log_location"] = 'STDOUT'
  - default["chef_debug"]["debug"]["node_name"] = 'admin'
  - default["chef_debug"]["debug"]["validation_client_name"] = 'chef-validator'
  - default["chef_debug"]["debug"]["chef_server_url"] = 'http://127.0.0.1:8889'

  Windows default:
  - default["chef_debug"]["debug"]["client_key"] = 'C:/Users/vagrant/AppData/Local/Temp/kitchen/client.pem'
  - default["chef_debug"]["debug"]["validation_key"] = 'C:/Users/vagrant/AppData/Local/Temp/kitchen/validation.pem'
  
  Linux default:
  - default["chef_debug"]["debug"]["client_key"] = '/tmp/kitchen/client.pem'
  - default["chef_debug"]["debug"]["validation_key"] = '/tmp/kitchen/validation.pem'
```