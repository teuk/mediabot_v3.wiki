# Available commands (showcommands)

Every user added to the bot can see what commands are available for him on a given channel.

In the section "addchan" you could see how to register channel #irc to user foo, the bot joined #irc and the user foo was granted the level 500 of this channel. To see available command on a channel, you can type in channel :

```

m showcommands

```

Example


```

10:19:18    @foo | m showcommands

|10:19:18     BNC  -- | mediabot (mediabot@mediabot.mediabot.rules): Available commands on #irc
│10:19:18     BNC  -- | mediabot (mediabot@mediabot.mediabot.rules): Level 500: part
│10:19:20     BNC  -- | mediabot (mediabot@mediabot.mediabot.rules): Level 450: join chanset
│10:19:22     BNC  -- | mediabot (mediabot@mediabot.mediabot.rules): Level 400: add del modinfo
│10:19:24     BNC  -- | mediabot (mediabot@mediabot.mediabot.rules): Level 100: op deop invite
│10:19:26     BNC  -- | mediabot (mediabot@mediabot.mediabot.rules): Level  50: kick topic
│10:19:28     BNC  -- | mediabot (mediabot@mediabot.mediabot.rules): Level  25: voice devoice
│10:19:30     BNC  -- | mediabot (mediabot@mediabot.mediabot.rules): Level   0: access chaninfo login pass newpass ident showcommands

```

The user foo has access to all channel related commands from 0 to 500. Having a 500 channel level means that the user is the owner of the channel (#irc in this example).

## part command

You can make the bot part the channel

```
08:22:24     @foo | m part
08:22:24      <-- | mediabot (mediabot@mediabot.mediabot.rules) a quitté #irc (At the request of foo)
```

## join command

It's hard to use the syntax (which exists for example from the console channel)

```
m join #channel
````

If the bot has been parted from #irc example channel with the previous command but you can also do

```
/msg mediabot join #channel
```

Example
```
09:06:58     BNC  -- | MSG(mediabot): join #irc
09:06:58      --> | mediabot (mediabot@mediabot.mediabot.rules) a rejoint #irc
```

## chanset command

The available chanset flags are

- Youtube
- UrlTitle
- Weather
- YoutubeSearch
- NoColors
- AntiFlood
- Hailo
- HailoChatter
- RadioPub
- Twitter

The syntax is (ex for Youtube)

```
m chanset +Youtube
```
and
```
m chanset -Youtube
```

To set or unset a flag for the channel

# 🧰 Channel Management (Private Commands)

The following commands must be sent **in private message** to the bot. They allow authorized users to manage IRC channels registered in Mediabot.

---

### `addchan <#channel> <owner_nick>`

Registers a new channel and assigns ownership to the given nick (must already exist as a user).

**Example:**
```
/msg Mediabot addchan #coolkids Teuk
```

---

### `chanset <#channel> <key> <value>`

Changes a channel setting, such as `chan_owner`, flags, description, etc.

**Example:**
```
/msg Mediabot chanset #coolkids chan_owner Zed
```

---

### `purge <#channel>`

Removes a channel from the database. The bot will leave and forget it entirely.

---

### `join <#channel>`

Makes the bot join a previously registered channel.

---

### `part <#channel>`

Makes the bot leave a registered channel, without deleting its configuration.

---

### `add <nick> <#channel> [level]`

Grants a user access to a channel with optional access level (default is 10).

**Example:**
```
/msg Mediabot add Zed #coolkids 20
```

---

### `del <nick> <#channel>`

Removes a user from the access list of the given channel.

---

### `op <nick> <#channel>`

Gives +o (operator) mode to the user in the channel.

---

### `deop <nick> <#channel>`

Removes operator status from the user.

---

### `voice <nick> <#channel>`

Gives +v (voice) mode to the user.

---

### `devoice <nick> <#channel>`

Removes voice mode from the user.

---

### `kick <nick> <#channel> [reason]`

Kicks a user from the channel, optionally providing a reason.

---

### `topic <#channel> <new topic>`

Sets the channel topic.

---

### `chaninfo <#channel>`

Displays information about the channel, including owner, flags, description, etc.

---

### `chanlist`

Lists all known channels managed by the bot.

---

### `chanstatlines <#channel>`

Shows statistics for a channel (message activity, line counts, etc.).

---

### `checkhostchan <nick> <#channel>`

Checks the stored hostmask used by a user in a given channel.
