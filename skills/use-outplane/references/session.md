# Signing in, organizations, and this directory

Which credential answers, which organization it acts on, and which application a command means

**Do not answer a flag, a limit or an allowed value from memory.** Read it:

- `outplane schema login` lists every command in this group with its flags, types,
  allowed values, output fields and error codes. Local, no credential, generated from
  what the binary runs.
- `https://docs.outplane.com/docs/cli/login.md` has the product behaviour and the limits.
  Every documentation page is served as plain Markdown by appending `.md`, and
  `https://docs.outplane.com/llms.txt` says which page covers what.

When this file disagrees with either of them, they win.

## Signing in

```bash
outplane login
```

This opens the console and waits. Approving there hands the token to a listener on the
loopback address of this machine, so the token is never displayed, copied or pasted, and
never lands in a terminal's history. The listener accepts one delivery, only from
loopback, and only when it carries back the one-time value that process generated.

Where there is no browser, the same command prints the address and reads a token that
the user pastes. Nothing about that is an error, and `--no-browser` asks for it directly.

**Do not run `login` on the user's behalf and then wait silently.** If the flow falls
back to pasting, relay the address to the user the moment it appears.

`--token-stdin` reads a token from standard input. `--token` takes it as an argument and
is the form to avoid: arguments are visible in process lists and in most pipeline logs.

A token belongs to one organization, the one selected in the console when it was
created, so signing in again **adds** a credential rather than replacing one. Signing in
asks the API once which organization the token acts for; a token the API turns down is
not stored and fails with `auth.token_rejected`, exit `3`.

Tokens are created, listed and revoked in the console. Revoking one takes effect within
a minute, and removing a member from the organization revokes the tokens they created
there.

## Which organization a command acts on

The first of these that is set wins, and `outplane status` reports the winner in
`orgSource`, which is the fastest way to answer "why is it doing that":

| Order | Source |
| --- | --- |
| 1 | `--token` |
| 2 | `OUTPLANE_TOKEN` |
| 3 | `--org` |
| 4 | `OUTPLANE_ORG_ID` |
| 5 | the directory link |
| 6 | `outplane org use` |

A token from 1 or 2 decides the organization by itself: it acts for its own organization
and nothing else. `--org` beside it must name that same organization, or the command
stops with `context.org_token_conflict`.

```bash
outplane status --json                 # who, which organization, and why
outplane org list --json               # organizations this machine has a credential for
outplane org use <slug>                # this machine's default
outplane app list --org <slug>         # just this once
```

`org list` lists organizations with a **stored credential**, not organizations you
belong to. One missing from it has not been signed in to on this machine; it does not
mean the organization does not exist. An empty list is a normal result.

## Linking a directory

```bash
outplane link checkout      # remember the organization and the application here
outplane status --json      # confirm it is the one winning
outplane unlink
```

The link is written in the current directory. A link already present in a parent is not
edited; the new one shadows it for this subtree. An application reference is matched
exactly, against the id, then the name, then the display name. There is no fuzzy
matching, and a display name shared by two applications is an error rather than a guess.

`unlink` removing nothing is a success, so a teardown script can run it unconditionally.

## Status and identity

`status` exits `0` even when nothing is configured: it is a report, and the findings are
in the fields. Branch on `signedIn` and `orgSource`. Use `whoami` when you want a
command that **fails** on a missing credential.

`status` makes no network request, so a token revoked or expired in the console still
reads as fine there and only fails on the next real command. `whoami` answers a stored
credential locally too; with `OUTPLANE_TOKEN` it asks the API for the token's
organization, which makes it the check to run first when a token's validity is the
question.

## Repositories

```bash
outplane repos --json
```

The list belongs to the person who created the token, not to the organization, so two
members of one organization can see different repositories and each can only create
applications from their own. An empty list means nothing has been connected yet, which is done in the console;
the address is in the output and in the error.

## Updating

```bash
outplane update --check     # says what it would do, does nothing
outplane update
```

It replaces the binary using whichever way it was installed. An installation that neither
the install script nor npm placed exits `2`: whatever put it there should replace it.

**Exit `9` from any other command means the API has stopped serving that release**, and
this is the command that fixes it. It is the one failure with a single known remedy.

## When there is no command for it

```bash
outplane api GET /App/GetAppsByOrganizationId
outplane api POST /Some/Endpoint --data @body.json --yes
```

An escape hatch to the API for endpoints the CLI has no command for. It handles the
credential and the response envelope; what is left is the method and the path.

It behaves like an escape hatch on purpose. It cannot tell what a call will change, so
anything other than a read needs `--yes`, and **under an agent harness a write is refused
whatever flags it is given**. There is no `--confirm-name` here, because the command
cannot know which resource is being changed or what it is called.

Where a named command exists, use that instead: it validates before sending, explains its
failures, reports what changed, and can be rehearsed with `--dry-run`. Check first:

```bash
outplane schema | jq -r '.commands[].name'
```
