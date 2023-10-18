# General
## Normal upgrade
1. Navigate to the current git clone

        cd indi-allsky

1. Pull the latest changes via git

        git pull origin main

1. Stop indi-allsky & gunicorn

        systemctl --user stop indi-allsky
        systemctl --user stop gunicorn-indi-allsky

1. Re-run setup.sh to configure system.  _This step is not always required, the indi-allsky service will usually indicate when it is necessary._

        ./setup.sh

     * If you get a message about repositories not being valid, you may have to re-enable NTP time sync

             sudo timedatectl set-ntp true

1. Restart indi-allsky

        systemctl --user start indi-allsky


## Web-only upgrade
1. Navigate to the current git clone

        cd indi-allsky

1. Pull the latest changes via git

        git pull origin main

1. Stop gunicorn

        systemctl --user stop gunicorn-indi-allsky

1. Re-run setup.sh to configure system

        ./misc/upgrade_web.sh

## Docker upgrade path

https://github.com/aaronwmorris/indi-allsky/wiki/Docker#updating-indi-allsky

# Rename master branch to main
The master branch was renamed to `main` on Feb 17, 2023.  The following commands may be used to rename the branch on your local clone.

    git branch -m master main
    git fetch origin
    git branch -u origin/main main
    git remote set-head origin -a
