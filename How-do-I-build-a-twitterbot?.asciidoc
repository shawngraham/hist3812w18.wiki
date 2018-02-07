We are going to use [Cheap Bots Done Quick](https://cheapbotsdonequick.com/).

1. set up a new twitter account.
2. go to [Cheap Bots Done Quick](https://cheapbotsdonequick.com/) and hit 'sign in with twitter'.

Warning: you've now created a twitter bot! Time to make it say something interesting. The source code for your bot is in the editing window labelled 'tracery JSON'. (JSON is a data format).

Everything between the `{` and `}` is the source code for your bot. Consider this:

```
{
	"name": [
		"Bertram",
		"Arabella",
		"Cecil"
	],
	"occupation": [
		"baker",
		"wizard",
		"soldier"
	],
	"origin": [
		"#name# the #occupation#"
	]
}

```

When this bot tweets, it looks at the `origin`, and tweets the phrase between the quotation marks. It might tweet out,

```Bertram the soldier```

or

```Arabella the baker```

or

```Arabella the wizard```

If there was a second phrase, eg 

```"#name# the #occupation#","The #occupation# is friends with #name#``` 

there would be a 50/50 chance that the tweet would be that second phrase. Your bot always builds your tweet from the "origin" key.

To add more complexity to this bot, you would add more keys - the words between `#` marks - and add lists. A handy tool for making lists in the right format is [delim](http://delim.co/#).

At the bottom of the tracery json window you'll see some options for testing your bot, and for setting up how frequently your bot tweets.

Handy dos and don'ts: Do be creative. Don't include actual usernames in the texts that your bot will tweet out. It's possible to make your bot respond to others' tweets; this is a bit more complicated but I can show you.