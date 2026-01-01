Today, #2 issue is created. We gonna fix it.
### Fixing faster
__1. Check if there is no "$"__

Check if it does not prompt you and you never have pressed Ctrl+C (or Command+C).

__2. Check correct files are in the server dir__

__3. Use educational mode__

Run this:
```bash
paternmal --educational --on
```
---
If nothing works, reinstall PaternMal. Use:
```bash
mkdir ~/backup
cp -r ~/.paternmal ~/backup/.paternmal
sh paternmal-install.sh uninstall
sh paternmal-install.sh
rm -rf ~/.paternmal
mv ~/backup/.paternmal ~/.paternmal
source ~/.bashrc
paternmal --help
```
then repeat these steps.