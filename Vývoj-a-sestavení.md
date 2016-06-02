#Sestavení modulu search

##Gradle build v Idea
Soubor pro Gradle build je v `search/build.gradle`

tasks:
clean build

vm options:
-Dfile.encoding=UTF8 -Dfile.encoding=UTF8 -XX:MaxPermSize=1024m -Xms4096m -Xmx8192m

Po sestavení je se soubor war nachází v `search/build/libs/search.war`