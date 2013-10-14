# Práce s GITem

Základy práce s GITem:

http://www.root.cz/clanky/git-config-commit-e-mail-a-browsing/



Dobré prostředí pro GIT ve Windows:

http://sourceforge.net/projects/gitextensions/


Kniha (v html i pdf) pojednává o gitu v českém překladu

http://git-scm.com/book/cs


Demo představující základní (i pokročilé) operace v GITu

http://pcottle.github.com/learnGitBranching/?demo



## Odstranění submodulu

Pokud někdo odstranil submodul a dělá vám to nepořádek v repozitáři, proveďte následující:

* Delete the relevant section from the .gitmodules file.
* Delete the relevant section from .git/config.
* Run git rm --cached path_to_submodule (no trailing slash).
* Delete directory with subodule metadata: 
    rm -rf  .git/modules/path_to_submodule
* Delete the now untracked submodule files: 
    rm -rf path_to_submodule


http://stackoverflow.com/questions/1260748/how-do-i-remove-a-git-submodule