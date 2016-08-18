# Import od IntelliJ IDEA

1. Otevřeme Ideu -> import project, kde najdeme složku Krameria 
3. Vybereme *Import project from external model* -> Gradle
4. Vybereme *Use default gradle wrapper (recommended)*. Tato možnost nemusí být dostupná, potom tedy vybereme *Use customizable gradle wrapper*. Tyto nastavení znamenají, že Idea bude používat vlastní *Gradle* (v jej Linuxu nemusíme instalovat)
5. Zvolíme *Gradle JVM*. Pozor toto je *JVM*, který používá Gradle, a ne kód projektu. Asi bude nutné vložit do souboru *.profile* cestu ke staženému Oracle JDK např.: `export JAVA_HOME=~/jdk1.7.0_79`

# Sestavení modulu search

## Gradle build v Idea
Run/Debug Configurations -> Gradle

Gradle project: vybereme celý projekt Kramerius přes [ikonou složky](http://stackoverflow.com/a/37418429/1303387), ne přes `...` 
V Idei 16 nám to způsobilo [tuto chybu](https://gist.github.com/kenji1322/1e59426f0f264e06a61946c657c196c6) při buildu


tasks:
clean build

vm options:
-Dfile.encoding=UTF8 -Dfile.encoding=UTF8 -XX:MaxPermSize=1024m -Xms4096m -Xmx8192m

Po sestavení je se soubor war nachází v `search/build/libs/search.war`