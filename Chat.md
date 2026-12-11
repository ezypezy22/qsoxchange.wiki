# Chat

Talk with other stations running QSOXchange, in four rooms: **General**, **DX**, **HF** and **VHF/UHF**, with who's online.

## Turning it on

**Settings › Chat**: turn it on. A new install has the QSOXchange chat server (`wss://chat.vk2yi.com:23755/ws`) filled in; you can
use any other QSOXchange chat server instead. Only encrypted (`wss://`) servers are accepted.

### Your callsign is registered

The first time you join a server, it registers your callsign to this computer with a secret key (kept in your settings), so no one
else can chat as you.

- **A new callsign waits for the server's operator to approve it.** The chat says it's waiting and checks again every 30 seconds.
- A callsign registered to someone else is refused, with a message saying to ask the operator to remove it.
- Moving to a new computer? Ask the server's operator to remove your callsign, then join from the new one.

## Using it

- Click a room to open it. A room with messages you haven't seen pulses, and its button says how many.
- **Pop-ups**: a message you're not looking at shows for 8 seconds in the corner of the window. Click it to go to its room. Off
  until you turn it on.
- **Notifications**: when QSOXchange isn't in front, the chat is hidden or the message is in another room, a message shows as a
  system notification (and flashes the taskbar button on Windows). Turn them off in **Settings › Chat**.
- **Ping**: when you're in another program, a message from someone else plays a short, quiet two-note ping (once for a burst of
  messages). Turn it off, or hear it with **Test**, in **Settings › Chat**. If it stays silent, click anywhere in QSOXchange once
  after starting it: some systems hold back sound until the window has been used. *New in the release after 26.12.23.*
- **Emoji**: the 🙂 button beside **Send** opens a picker; click one to put it in your message. Typed `:)`, `:D`, `;)`, `:(`, `:P`,
  `:O`, `:/` and `<3` show as emoji too. *New in the release after 26.12.24.*
- **Its own window**: the chat opens in a window of its own when QSOXchange starts (**Pop back in** puts it in the side panels for
  now). Turn that off in **Settings › Chat**. The window opens at 440 × 620; drag it to the size you like, and it opens that size
  next time. *New in the release after 26.12.24.*
- **Post a spot**: right-click a spot in the [DX cluster](DX-Cluster-and-Spots) or on the [band spectrum](Band-Spectrum) and
  choose **Post … in chat**. It goes to the **DX** room as `VK9XX 14025.0 Norfolk Island · CW up 2 (VK2YI 07:12Z)`, and the chat
  opens that room. *New in the release after 26.12.24.*
- Hiding the Chat panel keeps you connected and online, but quiet: no notifications while it's hidden.

The chat panel is in the **Advanced** view, and can be popped out.

## For server operators

The operators of a server (listed in `QSOX_CHAT_ADMINS` on it) get a **Callsigns** button in the chat: who's waiting, approved and
blocked, with **Approve**, **Remove** and **Block**. It shows a count and pulses when someone is waiting.

To run your own server, see
[chat-server/README.md](https://github.com/ezypezy22/qsoxchange/blob/main/chat-server/README.md).
