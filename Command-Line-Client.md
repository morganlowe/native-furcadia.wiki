# Command-Line Client (`furc-cli`)

`furc-cli` is a lightweight terminal Furcadia client for connecting, chatting, monitoring Pounce watchlists, and testing raw protocol commands from a shell or script.

---

## Command-Line Flags

```text
Usage: furc-cli [--host HOST] [--port PORT] [--name CHAR | --account EMAIL] [--password PASS] [--watch NAME ...] [--timeout-secs N]
```

| Flag | Description |
| --- | --- |
| `--host HOST` | Override the Furcadia server hostname (defaults to `DEFAULT_HOST`) |
| `--port PORT` | Override the Furcadia server port (defaults to `DEFAULT_PORT`) |
| `--name CHAR` | Log in with a specific character name (or select a character when combined with `--account`) |
| `--account EMAIL` | Log in using an account email address (auto-selects if the account has 1 character, or lists characters if multiple) |
| `--password PASS` | Account or character password |
| `--watch NAME ...` | Comma-separated character names to watch in Pounce |
| `--timeout-secs N` | Exit automatically after `N` seconds |
| `-h`, `--help` | Print usage and exit |

---

## Examples

### Log in with a Character Name

```sh
furc-cli --name CharacterName --password 'your-password'
```

### Log in with an Account Email and Watch Pounce Friends

```sh
furc-cli --account you@example.com --name CharacterName --password 'your-password' --watch FriendOne,FriendTwo
```

*(If your account only has one character, `--name` is optional and `furc-cli` will auto-select it.)*

---

## Interactive Slash Commands

Once connected, any plain text line is sent as speech in the current dream. The following interactive commands are also supported:

| Command | Action |
| --- | --- |
| `/say <text>` | Explicitly send chat speech |
| `/wh <target> <text>` | Whisper `<target>` |
| `/onln <name>` | Check whether `<name>` is online |
| `/glook <name>` | Look up `<name>`'s description and profile |
| `/who` | List players in the current dream |
| `/watch <name>` | Add `<name>` to the Pounce watchlist |
| `/unwatch <name>` | Remove `<name>` from the Pounce watchlist |
| `/pounce` | List current Pounce statuses |
| `/raw <cmd>` or `` `<cmd> `` | Send a raw Furcadia protocol command |
| `/quit` | Disconnect and exit |

---

## Security Notice in CLI Output

Just like the GUI, `furc-cli` performs the Dragonroar handshake and upgrades to TLS 1.2 without certificate verification because Furcadia's game server uses a legacy/expired TLS certificate. It prints an explicit security notice to `stderr` whenever certificate verification is bypassed, and refuses to send credentials if TLS setup fails.

---

**Next:** [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
