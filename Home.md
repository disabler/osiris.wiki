# Bot commands
## These commands are available for owner from any bot's jid:

- sh <command> - execute shell command
- exec <command> - execute python code
- update - update bot from git repository
- quit - shutdown bot
- restart - restart bot
- stats - show some statistic

## These commands are available for anybody from any bot's jid:

- help - short help
- about - about me

### Translate jid's
- [from] [to] text - translate text
- list - show list of available languages
- info [lang1] [lang2] [...] - show description of language
- set [lang] - set default language for translate

### Feeds jid
- ```show``` - show feeds for current jid
- ```clear``` - remove all feeds
- ```add url time mode``` - add feed where:

    - ```url``` - url of feed with or without "http://"

    - ```time``` - time between feed check. f.e: 20m or 2h

    - ```mode``` - one of three modes:

        - ```head``` - only feed title

        - ```body``` - obly fedd body

        - ```full``` - title and body

allowed two keys:

* ```-url``` - show url of feed

* ```-headline``` - send message as headline

f.e: ```add bash.org.ru/rss 1h full-url-headline```

- ```del url``` - remove feed
- ```get url number_of_feeds mode``` - get feeds sintax like in "add" command
- ```new url number_of_feeds mode``` - get only new feeds sintax like in "add" command