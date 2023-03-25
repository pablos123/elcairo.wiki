#### Dependencies
```terminal
sudo apt install anacron
```
(You probably have it installed)

Create the the necessary directories and files to have a _user local_ `anacron` system.

```terminal
mkdir -p ~/.local/etc/ ~/.local/etc/spool/
touch ~/.local/etc/anacrontab
```
Add this lines to the `anacrontab` file:

```shell
SHELL=/bin/sh
RANDOM_DELAY=5

#Cinecli database population
# period in days   delay in minutes   job-identifier   command
10    1    cinecli.populate   cinecli database --silent populate
```

This will create a job that runs every 10 days with a delay of 1 minute + a random delay of 5 minutes, the name of the job is 'cinecli.populate' and the last strings are the command itself.

Then add the next lines to your `.profile`:

```shell
if [ -d "$HOME/.local/etc/" ] && [ -f "$HOME/.local/etc/anacrontab" ] && [ -d "$HOME/.local/etc/spool/" ] ; then
anacron -t "$HOME/.local/etc/anacrontab" -S "$HOME/.local/etc/spool/"
fi
```

You can have this inside another if statement if you use anacron just for cinecli. Like I show in [Get notified!](https://github.com/pablos123/cinecli/wiki/Get-notified!)

---
##### More info
- https://linux.die.net/man/8/anacron
- https://man7.org/linux/man-pages/man5/anacrontab.5.html