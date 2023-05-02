#### Dependencies
```terminal
sudo apt install libnotify-bin
```
(You probably have it installed)

Then you can add the next lines in your `~/.profile` file.

```shell
if [ -n "$(which cinecli)" ] ; then
elcairo_delay=2

elcairo_movies_today=$(cinecli --reverse --no_separator --no_extra_info today)
( (echo "notify-send --expire-time=600000 \"📽️ El Cairo movies today 📽️\" \"" &&
echo "$elcairo_movies_today" &&
echo '"') | at "now + $elcairo_delay minutes") > /dev/null 2>&1

if [ "$(date +'%A')" = "Monday" ] ; then
week_movies=$(cinecli --reverse --no_separator --no_extra_info week)
( (echo "notify-send --expire-time=600000 \"📽️ El Cairo movies this week 📽️\" \"" &&
echo "$week_movies" &&
echo '"') | at "now + $elcairo_delay minutes") > /dev/null 2>&1
fi

if [ "$(date +'%A')" = "Friday" ] ; then
weekend_movies=$(cinecli --reverse --no_separator --no_extra_info weekend)
( (echo "notify-send --expire-time=600000 \"📽️ El Cairo movies this weekend 📽️\" \"" &&
echo "$weekend_movies" &&
echo '"') | at "now + $elcairo_delay minutes") > /dev/null 2>&1
fi

fi
```

**And there you have it!**

- You will be notified with today's movie shows of El Cairo when you login to your computer.
- You will be notified with week's movie shows when you login to your computer on monday.
- You will be notified with weekend's movie shows when you login to your computer on friday.

> The name of the day returned by the formatter in the `date` command depends on the locale!
---
##### More info

The script sends a notification two minutes after you login to your computer (graphically). I don't know the behaviour in a tty.

Is important to change `.profile` to achieve this, because, for example, `.bash_profile` is not readed by `i3` or `gnome`, `cinnamon`, etc. is only readed by bash when there is a login shell (`ssh`, `tty`, etc).

`.profile` is shell, not bash so, for example, you cannot do `[[` in an if statement.

