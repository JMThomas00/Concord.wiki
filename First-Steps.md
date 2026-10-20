From opening Concord for the first time to your first message. If you haven't installed it yet, start at [[Installing]].

## 1. Open Concord

Type `concord` in a terminal. If the installer only just put it on your `PATH`, you may need a new terminal window (not on Windows, where the installer fixes the window you ran it in).

Every launch starts with a short loading screen. Any key skips it.

## 2. The terms, then your profile

The first time, Concord shows its terms. After that it asks three things:

- **What should we call you?** Your alias: the name people see. You can change it any time.
- **Your email.** Servers send sign-in codes here (if they use email), and it stays on the servers you join.
- **A password.** It unlocks Concord on this computer, and signs you in to your servers.

That's your **profile**. One profile signs you in to every server you join, and you can keep several profiles on one computer (**Ctrl+P** on the login screen). More on that in [[Accounts and Profiles]].

## 3. Join a server

You need at least one server. There are three ways to add one.

### The official server

If you told the installer yes, `server.concordchat.cc` is already in your list. To add it by hand, use the form below with:

| Field | Value |
| --- | --- |
| Address | `server.concordchat.cc` |
| Port | `443` |
| TLS | on (press **Space** on the TLS field) |

### Any server, by its address

The **Add Server** form opens by itself when your list is empty. Later, press **Ctrl+N** from the main window, or from **Settings → Manage Servers**.

- **Name:** what you'd like to call it in your list.
- **Address and port:** whatever its owner gave you, such as `192.168.1.20` and `8080` on a home network.
- **TLS:** on for servers reached over `https` (usually port 443, like the official one); off for a server on your own network.

**Tab** moves between fields, **Enter** connects, **Esc** cancels.

### The Grapevine: browse public servers

The Grapevine is a directory of servers that chose to be listed. Open it with **Ctrl+G** on the login screen or the Add Server form, or with **Settings → Manage Servers → B**.
- Hubs are tabs across the top: **h** and **l** switch between them.
- **Tab** switches category, and **/** searches.
- Pick a server, press **Enter**, then **A** to join.

Listings never show a server's address. When you join, Concord gets a one-time pass from the hub and adds the server for you.

## 4. Unlock and sign in

Back on the login screen, type your password and press **Enter**.

![The login screen](images/login.png)

Concord then signs you in to every server in your list at once:
- **On a server you've never used with this profile,** it creates your account there with your profile's email and password.
- **On a server that checks email addresses,** a code screen opens. Type the 6-character code from the email, or press **Ctrl+R** to send it again. Spotted a typo in your email? **Ctrl+E** fixes it.
- **Forgot your password?** **Ctrl+F** on the login screen resets it with an emailed code, then changes it on your other servers too.

## 5. Say hello

The main window opens on the server's first channel.

![The main window](images/main.png)

Type a message at the bottom and press **Enter** to send it. **Ctrl+J** starts a new line, and markdown works (`**bold**`, `*italic*`, `` `code` ``, lists, links).

A few things to try next:
- **Tab** moves between panels: the server list, channels, messages and members. [[Getting Around]] covers the whole window.
- **`/help`** lists every slash command, with search.
- **Ctrl+T** opens the theme browser, with every theme previewed live.
- **Settings → Help & Guide** (**Ctrl+S**) is a quick guide to the keys, inside Concord.

## Running your own server?

The **first person to sign up** on a new server becomes its owner, so sign in to it before you share the address. [[Running a Server]] covers the rest.

**Next:** [[Getting Around]]
