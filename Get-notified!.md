You can get notified using your Linux machine.

There's a script in the cinecli repo to help you do it.

#### Dependencies:
```terminal
sudo apt install libnotify-bin
```
(You probably have it installed)

Then you can add the next lines in your `~/.profile` file.

```shell
elcairo_delay=2
elcairo_movies_today=$(cinecli --no_extra_info today)
( (echo "notify-send --expire-time=600000 \"📽️ El Cairo movies today 📽️\" \"" &&
echo "$elcairo_movies_today" &&
echo '"') | at "now + $elcairo_delay minutes") > /dev/null 2>&1
```

**And there you have it! You will be notified with today's movie shows of El Cairo when you login to your computer.**

-----------------------------------------------------------
##### More info:

The script sends a notification two minutes after you login to your computer (graphically). I don't know the behaviour in a tty.

Is important to change `.profile` to achieve this, because, for example, `.bash_profile` is not readed by `i3` or `gnome`, `cinnamon`, etc. is only readed by bash when there is a login shell (`ssh`, `tty`, etc).

`.profile` is shell, not bash so, for example, you cannot do `[[` in the if statement.

