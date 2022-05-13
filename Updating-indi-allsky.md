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
5. Restart indi-allsky
```
systemctl --user start indi-allsky
```