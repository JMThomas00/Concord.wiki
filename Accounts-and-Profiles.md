Concord has no central account. Each server keeps its own accounts, and your **profile** on your computer signs you in to all of them at once.

## Your profile

A profile is three things: an **alias** (the name people see), an **email** and a **password**. You make one the first time you open Concord (see [[First Steps]]).

- **The password** unlocks Concord on this computer, and is the password for your account on each server. Concord keeps it in `~/.concord/config.json`, so anyone who can use your computer account can use your profile. Protect that account accordingly.
- **The email** is how servers that send email reach you: sign-in codes and password resets. It stays on the servers you join; other members don't see it.
- **The alias** is your name on servers where you join for the first time. On each server you can also set a nickname with `/nick`.

## Several profiles on one computer

On the login screen, **Ctrl+P** (or *Not you?*) lists the profiles saved here.

![Profiles](images/profiles.png)

| Key | What it does |
| --- | --- |
| **Enter** | Switch to that profile. Every server signs out first, so nothing stays signed in as the last person. |
| **A** | Add a profile |
| **E** | Edit the alias or email: here, and on every server you're signed in to |
| **P** | Change the password, on every server |
| **F** | Forget the profile (press twice), with its saved sign-ins |

## How signing in works

When you unlock Concord, it signs in to every server in your list, using the email your profile last used there.

- **On a server this profile has never been on,** it creates your account there.
- **Anywhere else,** a wrong password or an email that's already taken is reported. Concord never makes a second account for you behind your back.
- **If a server signs you in under a different name than your alias,** the status bar says so. That server's account for your email belongs to someone else (or to an old name of yours). Use another email (another profile) to be yourself there.

## Email codes

Servers that send email check new accounts' addresses with a **6-character code**. The code screen opens by itself:
- type the code from the email;
- **Ctrl+R** sends it again (once a minute);
- **Ctrl+E** fixes a typo in your email or alias;
- **Esc** puts it off: select the server and press **Enter** to come back to it.

Codes last 15 minutes, and allow five wrong tries.

## Forgot your password?

On the login screen, press **Ctrl+F**:
1. pick a server;
2. type the code it emails you, and a new password;
3. Concord sets that password on your other servers too, and unlocks.

**A server that doesn't send email** asks for a temporary password in place of the code. Ask its admin: they can make one with `concord-server --reset-password <your email>`.

## Changing your details

- **Password:** **Ctrl+P → P** changes it on every server, and signs out your other sessions.
- **Email or alias:** **Ctrl+P → E**. On servers that check email addresses, the new email waits until you enter the code sent to it.
- **Nickname** on one server: `/nick <name>`, or `/nick clear`.

## Leaderboards

Game leaderboards show your name by default. To keep off a server's leaderboards, open **Settings → About → A**, choose that server and a game, and press **V**. Press **V** again to come back.

## Being a server's owner

The **first account created on a new server becomes its owner**, with every permission. An `admin_email` in the server's settings makes that account an admin too, once its email is verified (on servers that send email). See [[Running a Server]].
