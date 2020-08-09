## Creating our config.json & rec/ folder
Lets create our folder that the recordings will go into:

    mkdir rec/
Then create our `config.json` file:

    sudo nano config.json
Just to get us started, lets do the two main variables, keep in mind **you don't necessarily need a domain**, you can use an IP instead, just make sure to put http:// or https:// to make the links clickable in Discord:

    { 
	    "token": "DISCORD BOT TOKEN", 
	    "nick": "BOTS NICKNAME",
	    "url": "https://your_url",
	    "longUrl": "https://your_url/home",
	    "dlUrl": "https://your_url"
	    }
**Replace all of the defaults with your URL/domain.**

---

You can check variables in the `default-config.json` file located in `craig/craig/` via:

    cat craig/default-config.json