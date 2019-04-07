# Upgrading from an older version
**Belchertown 1.0 has portions that have been completely rewritten and files renamed. It is not recommended to upgrade from an older version to 1.0.** 

**Uninstall any old versions and install fresh with these instructions.**

1. Backup your weewx.conf just in case and save the `[[Belchertown]]` `[[[Extras]]]` you have since you will need those later. 
2. Uninstall Belchertown with the `wee_extension --uninstall Belchertown` command. Run `wee_extension --list` to make sure weewx thinks it's gone.
3. Manually check your `weewx/skins` folder for the `Belchertown` and `Highcharts_Belchertown` folders. **Delete** any or both folder if they still exist.
4. Then go to your `bin/user` folder and **delete** `belchertown.py` and **delete** `belchertown_highchartsSearchX.py` if they exist.
5. Then edit your weewx.conf and look for the `[StdReport]` section. Within that section remove `[[Belchertown]]` and remove `[[Highcharts_Belchertown]]` skin sections. Save your `[[Belchertown]]` Extras so you can put them back after you install 1.0.
6. Download the Belchertown 1.0 zip file and run `wee_extension --install weewx-belchertown-1.0.tar.gz`
7. Reconfigure your `[[Belchertown]]` Extras in weewx.conf, making sure `belchertown_root_url` is not missing.
8. Restart weewx and wait for an archive interval for the site to be generated.

# Graphs
[Charts Wiki Page](https://github.com/poblabs/weewx-belchertown/wiki/Belchertown-Charts-Documentation)

The majority of the changes in 1.0 involve the graphs. The graph system was 100% rewritten and is more efficient. The `Highcharts_Belchertown` subskin has been removed. 

As a result 1.0 comes with 4 defaults graphs - which look different than previous versions. To add, change or remove graphs please read the [Charts Wiki Page](https://github.com/poblabs/weewx-belchertown/wiki/Belchertown-Charts-Documentation). It walks you through how to create the new `graphs.conf` file and begin editing your graphs to show all the custom observations you want to show. 