Drop this in your shell's config (TODO: this is written for zsh, but bash has a similar function):

```shell
function command_not_found_handler(){
    junest -f -- $@ || echo "Command not found:" + $1
}
```

And now any commands that are not found on your native linux system, get tried inside of junest!