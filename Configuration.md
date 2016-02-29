### Configure All The Things!

K9 has several config files for you to play with. Examples for all of them can be found in the `config` directory. The only one that you _need_ to play with is `auth.example.json`.

#### auth.json

This file is the most important piece of setting up K9. It looks like this:

```
{
  "email": "The registered email address of the bot",
  "password": "The password for the registered email address",
  "invite": "The invite URL for the server to connect to on first run",
  "owner_id": "The ID of the bot owner (run \@yourname on Discord to get this)"
}
```

Should be pretty self explanatory. If it's not, please feel free to let us know. However... if you don't have a configured `auth.json` file, K9 will fail to start and he'll be sad.

#### config.json

Not much to see here yet... But... more will appear in time. For now, here's the `config.json` file:

```
{
  "trigger": "The key or string used to identify bot commands (we recommend !)",
  "giphy_api_key": "Your Giphy API key. If blank, we'll use the beta API key",
  "giphy_rating": "Limit Giphy by rating (y, g, pg, pg-13 or r)"
}
```