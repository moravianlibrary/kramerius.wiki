Stáhneme repozitář Krameria do složky `moravianlibrary-kramerius`

    $ git clone https://github.com/moravianlibrary/kramerius.git moravianlibrary-kramerius
    $ cd moravianlibrary-kramerius

Přidáme upstream repozitář ceskaexpedice/kramerius

    $ git remote add upstream https://github.com/ceskaexpedice/kramerius.git

Stáhneme všechny změny z upstremu (ceskaexpedice/kramerius)

    $ git fetch upstream

Z tagu 5.3.3 (verze Kramerius 5.3.3) [vytvoříme novou větev](https://git-scm.com/book/en/v2/Git-Basics-Tagging#Checking-out-Tags) mzkgrafika_5.3.3 a přepneme se do ní.

    $ git branch mzkgrafika_5.3.3 5.3.3

Přepneme se do větve mzkgrafika. z větvě mzkgrafika [provedeme rebase](https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase) do větve mzkgrafika_5.3.3

    $ git checkout mzkgrafika
    $ git rebase mzkgrafika_5.3.3

Přepneme se do větvě mzkgrafika_5.3.3 a provedeme fast-forward merge

    $ git checkout mzkgrafika_5.3.3
    $ git merge mzkgrafika

Vše uložíme do repozitáře

    $ git push --set-upstream origin mzkgrafika_5.3.3









