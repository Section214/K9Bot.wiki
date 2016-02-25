### Configure All The Things!

K9 has several config files for you to play with. Examples for all of them can be found in the `config` directory. The only one that you _need_ to play with is `auth.example.json`.

#### auth.json

This file is the most important piece of setting up K9. It looks like this:

```
{
  "email": "The registered email address of the bot",
  "password": "The password for the registered email address",
  "invite": "The invite URL for the server to connect to",
  "owner_id": "The ID of the bot owner (run \@yourname on Discord to get this)"
}
```

Should be pretty self explanatory. If it's not, please feel free to let us know. However... if you don't have a configured `auth.json` file, K9 will fail to start and he'll be sad.

#### config.json

Not much to see here yet... So far it only has one variable, and that variable is set for you in the first run script. But... more will appear in time. For now, here's the `config.json` file:

```
{
  "trigger": "The key or string used to identify bot commands (we recommend !)"
}
```

#### db.json

Just ignore this... it doesn't _do_ anything. Yet.