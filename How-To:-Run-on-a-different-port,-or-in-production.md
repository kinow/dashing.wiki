Dashing runs on [Thin](http://code.macournoyer.com/thin/) behind the scenes. That means that any config for running thin works.
Example:

```
  dashing start -p 5000 -e production
```

## Run in the background

```
  dashing start -d
```
Stop dashing running in the background:
```
  dashing stop
```

## Service scripts

Scripts to run dashing as a service.

| Platform   |     Author     |
|------------|----------------|
| [Debian/Ubuntu](https://gist.github.com/gregology/5313326) | [Gregology](https://github.com/gregology) |