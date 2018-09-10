[Percona Toolkit](https://www.percona.com/doc/percona-toolkit/2.2/index.html) ってのを使うぞ
```
$ brew install percona-toolkit
```

そして叩く

```
$ pt-query-digest mysql-slow.log --limit 5
```