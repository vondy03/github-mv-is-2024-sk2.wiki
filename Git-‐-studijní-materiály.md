
## Základní git příkazy
- `git clone`
- `git fetch`
- `git branch`
- `git pull`
- `git push`

## Identifikace pro Git

### Ověření, jak je to nastaveno aktuálně
- `git config user.name`
- `git config user.email`

### Nastavení vaší indentifikace pro commity na školních počítačích
- `git config user.name "Matyáš Vondráček"`
- `git config user.email "matyas.vondracek@tul.cz"`

### Nastavení vaší identifikace na domácích počítačích
- `git config --global user.name "Matyáš Vondráček"`
- `git config --global user.email "matyas.vondracek@tul.cz"`
¨
### Zrušení identifikace (pro všechny repa v počítači)
- `git config --global --unset user.name`
- `git config --global --unset user.email`
