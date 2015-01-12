Paste this in **.git/config**

```
[core]
	repositoryformatversion = 0
	filemode = true
	bare = false
	logallrefupdates = true

[remote "origin"]
	url = https://github.com/Factor-X/citizens-reserve
	fetch = +refs/heads/*:refs/remotes/origin/*

[branch "master"]
	remote = origin
	merge = refs/heads/master

[remote "citizens-reserve"]
	url = https://git.heroku.com/citizenreserve.git
	fetch = +refs/heads/*:refs/remotes/heroku/*

[remote "citizens-reserve-dev"]
	url = https://git.heroku.com/citizens-reserve-dev.git
	fetch = +refs/heads/*:refs/remotes/heroku/*
```
