# Shared logging

Several computers logging into **one** log, for a multi-operator station or a field day. One computer (the **host**) keeps the log;
the others **join** it over the network.

## On the host

1. Open the log, then **Log ▾ › Share this log…** (up to 26.12.24, **Share ▾ › Share log…**).
2. Choose a **passphrase** of at least 8 characters and press **Start sharing**.
3. It shows the address the others type, such as `192.168.1.20:7373`. If your firewall asks whether to let QSOXchange accept
   connections, say yes.

The **Log** button reads **Log · sharing (2)** once others have joined. To stop, open it again and press **Stop sharing**.

## On each other computer

1. **Log ▾ › Join shared log…** (up to 26.12.24, under **Share ▾**)
2. Type the host's address, the passphrase, and **your own callsign** (it goes on each contact you make).

You then see the host's log, and logging, editing, deleting, the QTC window and the dupe checks all work on it. Every computer sees
the others' contacts as they're made. To stop, choose **Log ▾ › Leave the shared log**.

## Who does what

| The host | Each computer |
| --- | --- |
| Keeps the log, scores it, checks dupes | Its own radio, keyer and DX cluster |
| Gives out serial numbers, so two operators can't send the same one | Logs, edits and deletes on the host's log |
| Opens and makes logs, imports, exports, makes the Cabrillo and score sheet, edits the setup | — |

Contacts are stamped with the operator's callsign, shown in an **Op** column in the log. The host's own contacts carry the host's call.

A joined computer can't open or make another log, import or export, make the Cabrillo file, edit the setup, or pop out panels.

## If the connection drops

A joined computer rejoins by itself, trying after 1, 2, 4, 8 and then every 10 seconds, and loads the log again when it's back. The
title bar says it's rejoining. **A contact entered meanwhile is refused**, rather than going into the wrong log, so write it down and
log it once you're back. It gives up only if the host stops sharing or the passphrase no longer works.

A dead connection is noticed within about 30 seconds.

## Security

**The connection isn't encrypted.** Share only on a network you trust, or over a VPN such as Tailscale.

- The passphrase must be at least 8 characters.
- A computer that gets it wrong 5 times in 5 minutes is turned away for the rest of that time.
- Connections have 10 seconds to open and give the passphrase.

## Not done yet

- Logging while disconnected (contacts are refused, not queued).
- A warning when two operators call the same station on the same band at once (the host's dupe check does see each contact the
  moment it's made).
- Handing the log to another computer if the host fails.
- Finding hosts by themselves: you type the address.

For how it works inside, see
[docs/multi-station-logging.md](https://github.com/ezypezy22/qsoxchange/blob/main/docs/multi-station-logging.md).
