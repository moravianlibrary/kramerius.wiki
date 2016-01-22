Přidáme upstream repozitář ceskaexpedice/kramerius

    $ git remote add upstream https://github.com/ceskaexpedice/kramerius.git

Stáhneme všechny změny z upstremu (ceskaexpedice/kramerius)

    $ git fetch upstream

Vytvoříme novou větev a přepneme se do ní. Větev pojmenujeme např. mzk_grafika5.3.1

    $ git checkout -b mzk_grafika_5.3.1

Ve větvi mzk_grafika_5.3.1 sloučíme změny. Protože v tomto příkladu chceme krameria verze 5.3.1 najdeme si v repozitáři ceskaexpedice/kramerius číslo komitu pro verzi 5.3.1. V tomto případě to je `3640c1c`

    $ git merge upstream/master 3640c1c

Přidáme MZK CSS styly z větve zmkgrafika

    $ git merge origin/mzkgrafika

Vše pushneme do repozitáře

    $ git push --set-upstream origin mzk_grafika_5.3.1









