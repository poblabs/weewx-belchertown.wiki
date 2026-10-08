Debug mode makes the skin explain what it is doing. It writes messages about live updates (MQTT), the light and dark theme, times and dates, and the charts. It is the first thing to turn on when a page looks wrong or a feature doesn't work.

**To turn it on**, open `weewx.conf` in a text editor, add `belchertown_debug = 1` to the `[[[Extras]]]` part of the `[[Belchertown]]` section, save the file and restart weewx (`sudo systemctl restart weewx`):

```
[StdReport]
    [[Belchertown]]
        [[[Extras]]]
            belchertown_debug = 1
```

**Where the messages appear:**

* **In your browser.** Open your site, press F12 (on a Mac: Option + Command + I) and click the "Console" tab. Reload the page. The debug messages are listed there, and errors show in red.
* **In the weewx log.** This is where weewx writes what happened when it built the site. On most systems you can read it with `sudo journalctl -u weewx -n 300`, or by looking in the file `/var/log/syslog`. For more detail there, set `debug = 1` near the top of `weewx.conf` and restart weewx.

Set `belchertown_debug = 0` again when you are done. The README's [Debug mode](https://github.com/poblabs/weewx-belchertown#debug-mode) section has the same steps in short form.

**Reporting a bug?** Paste these into the [bug report](https://github.com/poblabs/weewx-belchertown/issues/new/choose):

1. The lines from the weewx log that mention `belchertown`, from around the time of the problem.
2. Any red lines from the browser console.
3. Your weewx version (`weectl --version`) and Belchertown version (in the footer of your site).
4. The `[[Belchertown]]` section of your `weewx.conf`, with passwords and API keys removed.
