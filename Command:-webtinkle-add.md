# Synopsis

```
webtinkle add <domain> -t <templateName>
```

# What it does?

It loads the template `<templateName>` and execute it in order to generate a file named `<domain>.conf` inside of the folder pointed by "nginx.configFolder", containing generated NGINX configuration. It also create another file named `<domain>.wtk` containing data about the template generation.


# Options

## `<domain>`
The domain name listened by NGINX. Equivalent to NGINX `server_name`.

## `-t <templateName>`, `--template <templateName>`
Defines the name of the template to load. If not specified, `default` will be used instead.