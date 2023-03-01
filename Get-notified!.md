You can get notified using your Linux machine.

There's a script in the cinecli repo to help you do it.

#### Dependencies:
```terminal
sudo apt install libnotify-bin
```
(You probably have it installed)

Then you can add the next lines in your `~/.profile` file.

```shell
cinecli_path="<absolute_path_to_your_cinecli_folder>"
if [ -d "$cinecli_path" ] ; then
    . "$cinecli_path/scripts/elcairo_notify"
fi
```

The conditional here is just to not break the `.profile` loading if you don't have cinecli anymore in that path.

**And there you have it! You will be notified with today's movie shows of El Cairo when you login to your computer.**

-----------------------------------------------------------
##### More info:

The script:
```shell
elcairo_delay=2
elcairo_movies_today=$(python3 "$cinecli_path/cinecli.py" --no_extra_info elcairo today)
( ( echo "notify-send --icon=$cinecli_path/icons/elcairo.png --expire-time=600000 \"📽️ El Cairo movies today 📽️\" \"" &&
    if [ -n "$elcairo_movies_today" ]; then
        echo "$elcairo_movies_today";
    else
        echo "  No movies today 😔";
    fi &&
        echo '"' ) | at "now + $elcairo_delay minutes") > /dev/null 2>&1
```

This assumes that you set the `$cinecli_path` variable as shown in the lines above.

The script sends a notification two minutes after you login to your computer (graphically). I don't know the behaviour in a tty.

Is important to change `.profile` for to achieve this, because, for example, `.bash_profile` is not readed by `i3` or `gnome`, `cinnamon`, etc. is only readed by bash when there is a login shell (`ssh`, `tty`, etc).

`.profile` is shell, not bash so, for example, you cannot do `[[` in the if statement.

