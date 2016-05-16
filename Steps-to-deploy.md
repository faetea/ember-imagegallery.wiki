1. Create a gh-pages branch locally and check it out.

1. Remove /dist from `.gitignore` and commit.

1. Run `ember build --environment=production`, add dist, and commit.

1. Use `git subtree push --prefix dist origin gh-pages` to create a new gh-pages branch on GitHub composed only of the dist directory.

```
$ ember build --environment=production
version: 2.4.2
Built project successfully. Stored in "dist/".
```

```
$ git subtree push --prefix dist origin gh-pages
git push using:  origin gh-pages
Counting objects: 31, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (29/29), done.
Writing objects: 100% (31/31), 1.76 MiB | 1.46 MiB/s, done.
Total 31 (delta 2), reused 3 (delta 0)
To git@github.com:faetea/ember-imagegallery.git
 * [new branch]      4c7be58d2ff5638ea9651214e25b90c730ecca60 -> gh-pages
```

Referenced From:
- [Deploying Ember Apps based on the GA's ember-template to gh-pages](https://gist.github.com/MattB-GA-Boston/b0ca9eb9e8ccccae421666984bd83548)
- [Deploying a subfolder to gh-pages](https://gist.github.com/cobyism/4730490)