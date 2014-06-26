**Výhody použití Dockeru**

Celá instalace Krameria je zabalená v kontejneru a nemusíte se tedy starat o různé prerekvizity a závislosti. Kontejner obsahuje otestované prostředí a vše, co je nutné pro stabilní běh digitální knihovny. Pokud se v kontejneru provedou nějaké změny (aktualizace, úpravy), stačí použít příkazu `pull` a všechny změny se obratem projeví ve vaší instalaci. Díky celkovému konceptu řešení je migrace, zálohování a obhova systému velmi rychlá a jednoduchá.

Doporučujeme použít Ubuntu server verze 14.04 LTS.

**Příprava OS**
Připravte si server, který by měl mít parametry dostatečné pro běh Krameria (8GB RAM+, 2 jádra+, HDD 20 GB). Ideální bude, pokud budete mít k dispozici další disk, kam budete ukládat digitální obsah, metadata a konfigurační soubory. Jeho velikost zvolte s ohledem na velikost vaší sbírky. Disk naformátujte na EXT4 a na konci instalace k němu připojte adresář /kramerius-data/.


**Instalace Dockeru:**
Ačkoliv je Docker součástí oficiálního repozitáře Ubuntu, je tato verze příliš zastaralá. Aktuální Docker nainstalujete příkazem:
`curl -s https://get.docker.io/ubuntu/ | sudo sh`

**Kramerius se spustí příkazem:**
`docker.io run -v /kramerius-data:/kramerius-data  -t -i -p 80:80 martinrumanek/kramerius /init.sh`

Docker si stáhne všechny potřebné balíčky a nainstaluje Fedoru, Apache a Kramerius. Upraví také všechna potřebná nastavení v konfiguračních souborech. Nemusíte se tedy již o nic starat. Nastavení a data budou uložena do trvalého adresáře /kramerius-data. Takže i po vypnutí nebo odinstalování Dockeru zůstanou k dispozici. 

**Aktualizace Krameria**
Při aktualizaci je nutné stáhnout nový obraz příkazem
`docker.io pull martinrumanek/kramerius`
Po té je nutné Krameria restartovat. Prvně si zjistíme jméno kontejneru příkazem
`docker.io ps` jméno kontejneru (zpravidla jméno matematika/fyzika doplněné nějakým vtipným adjektivem). Následně kontejner vypneme příkazem `docker.io stop jméno` a zapneme standardně příkazem `docker.io run -v /kramerius-data:/kramerius-data  -t -i -p 80:80 martinrumanek/kramerius /init.sh`.


**Vypnutí služby mlocate (volitelný krok):**
Služba mlocate indexuje obsah disku (potřebné pro utilitu `locate`). Vzhledem ke spoustě malých souborů, které úložiště Krameria používá je velmi vhodné tuto služby vypnout (generuje netriviální zátěž disku).
`sudo chmod -x /etc/cron.daily/mlocate`

**Důležité upozornění**
Všechna hesla jsou nastavena při každé instalaci stejně. Je tedy nutné změnit heslo do administrace Krameria (krameriusAdmin).



