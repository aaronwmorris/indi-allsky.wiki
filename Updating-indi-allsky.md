# General
1. Navigate to the current git clone
```
cd indi-allsky
```
2. Pull the latest changes via git
```
git pull origin master
```
3. Stop indi-allsky & gunicorn
```
systemctl --user stop indi-allsky
systemctl --user stop gunicorn-indi-allsky.socket
```
4. Re-run setup.sh to configure system
```
./setup.sh
```
 * If you get a message about repositories not being valid, you may have to re-enable NTP time sync

        sudo timedatectl set-ntp true
5. Restart indi-allsky
```
systemctl --user start indi-allsky
```

# Rename master branch to main
The master branch was renamed to `main` on Feb 17, 2023.  The following commands may be used to rename the branch on your local clone.
```
git branch -m master main
git fetch origin
git branch -u origin/main main
git remote set-head origin -a
```