* [English](#English)
* [Français](#Français)
* [Español](#Español)

---

### English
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

---
### Français
# Mise à jour depuis une version précédente

Belchertown 1.0 a été entièrement ré-écrit et les fichiers ont été renommés. il est déconseillé de faire une mise à jour depuis une version précédente à la version 1.0

Désinstallez toutes les anciennes versions et faites une nouvelle installation avec les instructions suivantes :

1.  Par sécurité, sauvegardez weewx.conf et conservez la sous-section `[[Belchertown]] [[[Extras]]]`. Vous en aurez besoin plus tard.
    
2.  Désinstallez Belchertown avec la commande `wee_extension --uninstall Belchertown`. Lancez ensuite `wee_extension --list` afin de vérifier que l'extension n'est plus présente.
    
3.  Contrôlez manuellement, le dossier weewx/skins, plus précisément les dossiers Belchertown et `Highcharts_Belchertown`.  
    Supprimez les dossiers et le contenu existant.
    
4.  Ensuite, dans le dossier bin.user, supprimez les fichier `belchertown.py` et `belchertown_highchartsSearchX.py` s'ils existent.
    
5.  Puis éditez le fichier weewx.conf et cherchez la section `[StdReport]`. Dans cette section, supprimez les sections `[[Belchertown]]` et `[[Highcharts_Belchertown]]`. Sauvegardez toutefois `[[Belchertown]] [[[Extras]]]` afin de pouvoir restaurer ces données après l'installation de la version 1.0.
    
6.  Téléchargez le fichier Belchertown 1.0 zip file et lancez `wee_extension --install weewx-belchertown-1.0.tar.gz`
    
7.  Reconfigurez la section `[[Belchertown]] [[[Extras]]]` du fichier weewx.conf, et vérifiez à minima que `belchertown_root_url` soit bien présent.
    
8.  Redémarrez weewx et attendez qu'un cycle d'archivage se soit passé pour que le site soit régénéré.
    

# Graphiques

[Page Wiki Charts](https://github.com/poblabs/weewx-belchertown/wiki/Belchertown-Charts-Documentation)

La majorité des changements de la version 1.0 impacte les graphiques. Le système de graphiques a été ré-écrit à 100% et est plus efficient. Le sous-thème `Highcharts_Belchertown` a été supprimé.

Au final la version 1.0 contient 4 graphiques par défaut qui sont différents des versions précédentes. Pour ajouter, modifier ou supprimer des graphiques, lisez la page  [Charts Wiki](https://github.com/poblabs/weewx-belchertown/wiki/Belchertown-Charts-Documentation). Cela vous expliquera comment écrire le nouveau fichier `graphs.conf` et de pouvoir commencer à pouvoir créer vos propres graphiques afin de diffuser vos observations personnalisées.

---
### Español