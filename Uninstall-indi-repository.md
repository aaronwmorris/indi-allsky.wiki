# General
If you wish to manually compile indi, but you have already installed indi via Astroberry or other repository, you will need to uninstall the repository packages

## Uninstall packages

```
sudo apt-get remove indi-full libindi-data

sudo apt-get autoremove
```

## Remove repo
```
# astroberry
rm -f /etc/apt/sources.list.d/astroberry.list

# indi PPA
rm -f /etc/apt/sources.list.d/mutlaqja*.list
```