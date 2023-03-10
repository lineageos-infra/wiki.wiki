# LFS
Gerrit has support for Large File Storage. To use this: 

- Bother someone in #infra for this step:
  - Checkout refs/meta/config for All-Projects and add the repository to lfs.config:
    ```bash
    git clone ssh://review.lineageos.org/LineageOS/All-Projects
    cd All-Projects
    git fetch origin refs/meta/config; git checkout FETCH_HEAD
    <make your changes>
    git add lfs.config
    git commit -m "Add <project> to LFS"
    git push origin HEAD:refs/meta/config # or for review, refs/for/refs/meta/config
    ```

- In your repository, initialize lfs and add the file types with git lfs:

```bash
git lfs install
git lfs track "*.apk"
```
- And add some config so clones from github know how to find our LFS objects:

```gitconfig
[lfs]
    url = "https://review.lineageos.org/LineageOS/<your repo>.git/info/lfs"
    pushurl = "ssh://review.lineageos.org/LineageOS/<your repo>.git"
```

# Owner code review

Gerrit currently requires someone who isn't the change owner to +2 changes. This is implemented via inheritance from the Lineage-11.0-Projects project, with a block on -2..2 for Change Owners. Blocking [-2..2] allows (-1..1), blocking [2..2] allows (-2..2). You can't -2 your own changes, sorry please move them to a draft. 