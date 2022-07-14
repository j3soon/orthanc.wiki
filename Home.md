This is a non-official mirror of orthanc: https://hg.orthanc-server.com/orthanc/

You may want to refer to the official mirror (not up-to-date): [jodogne/OrthancMirror](https://github.com/jodogne/OrthancMirror)

This mirror converts the Mercurial repository to Git repository following [this guide](https://git-scm.com/book/en/v2/Git-and-Other-Systems-Migrating-to-Git#_mercurial).

More specifically, the following code is executed:
```sh
git clone http://repo.or.cz/r/fast-export.git /tmp/fast-export
hg clone https://hg.orthanc-server.com/orthanc /tmp/hg-repo
# Ignore author file
git init /tmp/converted
cd /tmp/converted
# pip3 install mercurial
/tmp/fast-export/hg-fast-export.sh -r /tmp/hg-repo

git remote add origin git@github.com:j3soon/orthanc.git
git push origin --all
git push origin --tags

rm -rf /tmp/fast-export
rm -rf /tmp/hg-repo
rm -rf /tmp/converted
```

Make sure to disable Travis CI before pushing.