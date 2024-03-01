# What is the config file used for?
This repository's config file, `config.json`, is used in nearly every file in order to access information that can easily change between forks and instances. Most notably, the token for Moebius-JS is held within the config file, which is why `config.json` makes an appearance in this repository's `.gitignore`. Protecting you bot's token is incredibly important, and you can read why below. If you feel confident in your Discord token knowledge, you can skip the content below directly to [Writing Your Config File](https://github.com/RingoOrigo/Moebius-JS/wiki/Making-Your-Config-File#writing-your-config-file).

# Why lock the bot's token behind a separate file?
A Discord bot's token is the single most important and private part of your bot, essentially being your bot's password. It's called a "client secret" for a reason. If your token is publicly available, any malicious programmer could easily hijack your bot and run their own code through it.

### What if my token isn't private?
If someone were to gain access to your bot's token, they can do a variety of things including, but not limited to,
1. Spam every server containing your bot
2. Spam all users your bot has interacted with via DMs
3. Delete all channels in every server
4. Kick or ban members of every server with your bot
5. Force your bot to leave every server it's in (In this event, it will most likely be removed by a server moderator)

### What should I do if someone has my bot's token?
Go to [Discord's Developer Portal](https://discord.com/developers/applications) and refresh your bot's token. Keep it private this time.

# Writing your config file
Below is a template config.json file. You want to replace each value with one corresponding to your bot. Keep your keys (the left value) the same.
```json
{
	"token" : "Your bot's token",
	"clientID" : "Your bot's user ID",
	"guildID" : "Your test server's ID",
	"status" : "a world in perpetuity",
	"botName" : "Moebius",
	"botRepo" : "https://github.com/RingoOrigo/Moebius-JS",
	"botCreator" : "Ringo Origo",
	"helpServer" : "https://discord.gg/e3ffGxdxzM",
        "mongoDBURI" : "Your MongoDB access URL",
	"currencyName" : "Ouro",
	"messageResponses": [
		"Your luck well and truly came to an end on the day you chose to disturb me.",
		"Rest assured, your disturbance has not gone unnoticed.",
		"<:Padraig:1212937819580932116> Think you can disturb me? <:DONTFORGETME:1212937847716454413>",
		"I will demonstrate beyond all doubt that there is no future for you in this world.",
		"I will end this dream of yours you call reality.",
		"Do not provoke me, Ouroboros."
	]
}
```
_Values that are not considered "sensitive" have been left in the template above, unaltered._