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