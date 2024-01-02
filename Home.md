<https://trac-hacks.org/wiki/TracDbftsPlugin> for Ubuntu 22.04.3 LTS

See also:

- <https://github.com/hilbix/tracbacklinkplugin/wiki>


# Usage

```
trac-admin my-trac initenv

git submodule add https://github.com/hilbix/tracdbftsplugin.git
( cd tracdbftsplugin && python3 setup.py bdist_egg )

ln -s --relative tracdbftsplugin/dist/*.egg my-trac/plugins/

trac-admin my-trac dbfts index
```

## Notes

```
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 22.04.3 LTS
Release:	22.04
Codename:	jammy

$ dpkg -l trac | cat
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
|/ Err?=(none)/Reinst-required (Status,Err: uppercase=bad)
||/ Name           Version      Architecture Description
+++-==============-============-============-=========================================================================
ii  trac           1.5.3+dfsg-1 all          Enhanced wiki and issue tracking system for software development projects
```

At my side the Ubuntu packages needed a patch to run, see <https://trac.edgewall.org/changeset/17575>:

```
$ diff -u {orig,patch}/usr/lib/python3/dist-packages/trac/util/presentation.py
--- orig/usr/lib/python3/dist-packages/trac/util/presentation.py	2023-08-04 10:45:19.776248573 +0000
+++ patch/usr/lib/python3/dist-packages/trac/util/presentation.py	2023-08-04 10:46:54.383536340 +0000
@@ -23,7 +23,10 @@
 
 from jinja2 import Markup, Undefined, contextfilter, evalcontextfilter
 from jinja2.filters import make_attrgetter
-from jinja2.utils import soft_unicode
+try:
+	from jinja2.utils import soft_unicode
+except:
+	from markupsafe import soft_str as soft_unicode
 
 from trac.core import TracError
 from .datefmt import to_utimestamp, utc
```

this gives

```
$ debsums trac --report-mismatches 
debsums: changed file /usr/lib/python3/dist-packages/trac/util/presentation.py (observed:ce54579880bf5dd4532029a9f1c7f0e8 expected:1330fe3c07de96f63f76f2506e394999) (from trac package)
```


# How this was created

Additional tools used for below workflow:

- <https://github.com/hilbix/gitstart> for `git empty`
- <https://github.com/hilbix/suid> for `suid nonet`

## Init

```
mkdir tracdbftsplugin &&
cd tracdbftsplugin &&
git init &&
git empty &&
git reset empty &&
git svn init --prefix=svn/ https://trac-hacks.org/svn/tracdbftsplugin/trunk &&
git svn fetch &&
git merge --allow-unrelated-histories svn/git-svn 
```

## Python3 fixes

```
$ git show  | cat
commit 2828c1981d98f341ae444e2a48ddec7303fbfd47
Author: webmaster@scylla-charybdis.com <Valentin Hilbig>
Date:   Sun Aug 6 21:09:00 2023 +0000

    tracdbfts/web_ui.py modified
    
    fixes ticket:10

diff --git a/tracdbfts/web_ui.py b/tracdbfts/web_ui.py
index c7f712c..51056c1 100644
--- a/tracdbfts/web_ui.py
+++ b/tracdbfts/web_ui.py
@@ -244,7 +244,7 @@ class TracDbftsSearchModule(Component):
                 yield nrev, drev, rev, cset.date, cset.author, cset.message
 
         href_cset = req.href.changeset
-        for reponame, repos in repos_map.iteritems():
+        for reponame, repos in repos_map.items():
             revs = [id_ for parent_id, id_ in entries if parent_id == reponame]
             iter_ = iter_cached if isinstance(repos, CachedRepository) else \
                     iter_direct
```

## Build

```
suid nonet python3 setup.py bdist_egg
```

## Remarks

You can leave away `suid nonet`.

- Setting up `suid nonet` is not very straight forward yet, so not explained here
- `suid nonet` runs command in the `nonet` namespace
- `suid nonet-mk` creates the `nonet` namespace which has networking disabled

You do not need `git empty`

- This is just a macro which creates an empty `git commit` to start a repository
- Beware: Pushing this empty commit to GitLab might crash the instance

```
$ git cat-file -p empty
tree 4b825dc642cb6eb9a060e54bf8d69288fbee4904
author  <> 0 +0000
committer  <> 0 +0000
$ git cat-file -p 4b825dc642cb6eb9a060e54bf8d69288fbee4904 | wc -c
0
```
