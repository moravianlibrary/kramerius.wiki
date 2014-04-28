**Výhody použití Dockeru**

Celá instalace Krameria je zabalená v kontejneru a nemusíte se tedy starat o různé prerekvizity a závislosti. Kontejner obsahuje otestované prostředí a vše, co je nutné pro stabilní běh digitální knihovny. Pokud se v kontejneru provedou nějaké změny (aktualizace, úpravy), stačí použít příkazu `pull` a všechny změny se obratem projeví ve vaší instalaci. Díky celkovému konceptu řešení je migrace, zálohování a obhova systému velmi rychlá a jednoduchá.

Doporučujeme použít Ubuntu server verze 14.04 LTS. Od této verze Ubuntu již existuje instalační balíček a není nutné přidávat repozitář Dockeru do zdrojů. Docker lze provozovat i v Debian, ale u něho je nutné nejprve aktualizovat jádro na verzi 3.10+. Ověřený návod pro Debian Wheezy, který obsahuje i postup aktualizace jádra je [zde](http://doduck.com/docker-install-on-debian-7/) (anglicky). 
Další možné OS pro běh Dockeru: 
* CoreOS
* RedHat

**Příprava OS**
Připravte si server, který by měl mít parametry dostatečné pro běh Krameria (8GB RAM+, 2 jádra+, HDD 20 GB). Ideální bude, pokud budete mít k dispozici další disk, kam budete ukládat digitální obsah, metadata a konfigurační soubory. Jeho velikost zvolte s ohledem na velikost vaší sbírky. Disk naformátujte na EXT4 a na konci instalace k němu připojte adresář /kramerius-data/.


**Instalace Dockeru:**
`sudo apt-get install docker.io`

**Kramerius se spustí příkazem:**
`docker.io run -v /kramerius-data:/kramerius-data -t -i -p 80:80 martinrumanek/kramerius /bin/bash`

Docker si stáhne všechny potřebné balíčky a nainstaluje Fedoru, Apache a Kramerius. Upraví také všechna potřebná nastavení v konfiguračních souborech. Nemusíte se tedy již o nic starat. Nastavení a data budou uložena do trvalého adresáře /kramerius-data. Takže i po vypnutí nebo odinstalování Dockeru zůstanou k dispozici. 

Pravděpodobně budete chtít, aby se Kramerius spouštěl automaticky při startu systému. V tom případě bude nutné upravit soubor /etc/rc.local.

**Přidáte do něho tedy řádek:**
`docker.io run -v /kramerius-data:/kramerius-data -t -i -p 80:80 martinrumanek/kramerius /bin/bash`
a uložíte. Pokud nyní zkusíte váš server restartovat měl by se Kramerius spustit sám. 

**Vypnutí služby mlocate (volitelný krok):**
Služba mlocate indexuje obsah disku (potřebné pro utilitu `locate`). Vzhledem ke spoustě malých souborů, které úložiště Krameria používá je velmi vhodné tuto služby vypnout (generuje netriviální zátěž disku).
`sudo chmod -x /etc/cron.daily/mlocate`

**Důležité upozornění**
Všechna hesla jsou nastavena při každé instalaci stejně. Je tedy nutné změnit heslo do administrace Krameria (krameriusAdmin). 

