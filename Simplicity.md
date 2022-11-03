helloSystem wants to create a simple yet powerful desktop experience.

* It should be no more complex than needed
* Simple is better than complicated
* Less, but better
* Small tools that each do one job well

On this page we collect some examples of what we mean by that.

## Example: Keep a user process running all the time

Use Case: I want to have `baloo_file` run all the time as a user process, and have it restarted if it crashes.

### The complicated solution

```
[Unit]
After=network.target
Description=...

[Service]
Group=...
ExecStart=/usr/local/bin/baloo_file
Restart=always
TimeoutStartSec=0
Type=simple
User=...
WorkingDirectory=...

[Install]
WantedBy=multi-user.target
```

1. Learn about all the fields and what they mean
1. Write something like the above
1. Find out how to name this file
1. Find out where to put this file and save it there
1. Activate this file using a command that needs to be found out
1. Start this service using a command that needs to be found out

### The simple but powerful solution

`daemon -r baloo_file`