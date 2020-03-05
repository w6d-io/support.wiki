Code pushed to Wildcard is deployed automatically whenever you push to the `master` branch or **tag** a commit. 

To **tag** a commit and deploy:
```bash
# tag the current commit as "v1.0.0"
git tag v1.0.0

# push tag
git push origin v1.0.0
```

> make sure wildcard is your origin with `git remote -v`
> ```
> origin	https://user-token:YOUR_SECRET_TOKEN@git-cx.w6d.io/somepath/mywebsite(fetch)
> origin	https://user-token:YOUR_SECRET_TOKEN@git-cx.w6d.io/somepath/mywebsite(push)
> ```
> if your wildcard remote is `wildcard` instead of `origin` you can simply push using
> ```
> git push wildcard v1.0.0
> ```

* [More on git tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
* [More on git remote](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
* [The gitflow model](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)