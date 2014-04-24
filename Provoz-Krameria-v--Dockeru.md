Dokument není hotový. Přijdťe prosím 28.4.2013

Doporučujeme použít ubuntu verze 14.04 LTS. Do něho nainstalovat Docker.
`apt-get install docker.io`

Kramerius se spustí příkazem:
`docker run -v /kramerius-data:/kramerius-data -t -i -p 80:80 martinrumanek/kramerius /bin/bash`
