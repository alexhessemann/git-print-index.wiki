* branches/
* config: INI-like file
* description: text file
* [gitk.cache]
* HEAD: text file
* hooks/: contains shell and perl scripts
* index: [git index file](https://git-scm.com/docs/index-format)
* info/
  * exclude: text file
  * refs
* logs/
  * HEAD: text file
  * refs/
    * heads/
      * master: text file
    * remotes/
      * origin/
        * HEAD: text file
* objects/
  * \<xx\>/
    * \<hash\>
  * info/
    * packs
  * pack/
    * pack-\<hash\>.idx: [git pack-idx file](https://git-scm.com/docs/pack-format)
    * pack-\<hash\>.pack: [git pack file](https://git-scm.com/docs/pack-format)
* packed-refs: text file
* refs/
  * heads/
    * master: text file
  * remotes/
    * origin/
      * HEAD: text file
  * tags/