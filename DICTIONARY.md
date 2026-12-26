# The Postern docs dictionary

**One term per concept. One concept per term.**

This is rule W1 of the docs house style, and it is the highest-leverage rule we
have: before this file existed, the running software was called *the gateway /
Postern / the app service / the stack / two containers / the published image*
inside a single section, and the record of agent requests had **seven** names
across two pages.

**The one exception:** a string that appears on a screen is quoted exactly as it
appears, in code font or bold, even when it breaks a rule here. The reader must be
able to match our words to their screen. `Sync every` stays `Sync every`
because that is what the Console prints.

---

## 1 · The terms

| concept | use this | never |
|---|---|---|
| the running software | **Postern** | the gateway, the app service, the stack, this gateway, your gateway, two containers, the published image |
| the computer Postern runs on | **the machine Postern runs on** | the box, the host, the server, the target machine |
| the computer the reader is sitting at | **your computer** | your laptop, the client machine, this end |
| port 8787 | **the Console port** | the admin surface, the REST edge, that admin group, the admin group |
| port 8788 | **the agent port** | the agent edge, the MCP edge, the agent-facing edges, the remote MCP edge |
| the per-agent credential | **the agent key** | bearer, the bearer token, the secret, a credential, a fresh secret, the token |
| to encrypt a stored credential | **encrypt** | seal, re-seal, sealed |
| the credential store | **the vault** | the encrypted store, the secret store |
| the record of agent requests | **the record** | the ledger, the audit log, the audit trail, the gate's memory, the log |
| a source's own credential | **your source password** | provider credential, upstream credential |
| how often Postern checks a source | **how often Postern checks** | cadence, the poll interval, the schedule |
| a computer with no screen | **a computer with no screen** | headless, a headless box |
| bound to 127.0.0.1 | **it only answers on the machine it runs on** | binds loopback, published on loopback, loopback-bound |
| to open a port to this computer only | **opened to this computer** | published, publishes that port |
| a port open to nothing | **not opened at all** | published nowhere |
| to create an agent key | **create** | mint (keep **Mint a key** where it is the button) |
| the AI program connecting to Postern | **the agent** | the client, the consumer, the harness |
| an AI program running on a company's servers | **a hosted agent** | hosted client, cloud client, a vendor cloud |
| one area of life Postern covers | **a sector** | a domain, an area, a scope |
| permission for one agent to reach one sector | **a grant** | permission, access, entitlement |
| the one folder that holds everything Postern keeps, `~/.postern` unless you name another | **the home folder** | the data folder, the data directory, the install folder, the Postern directory |
| the file in the home folder that holds every setting | **`settings.env`** | the config, the environment file, the env file, `.env` (that is the Docker install's file) |
| Postern installed with `npm install -g postern`, or run with `npx postern` | **the npm install** | the package, the local install, the native install |
| Postern as it ran up to image 0.1.4: two containers from `docker-compose.yml` | **the Docker install** | the container install, the old image, the compose install, the stack, the old install |
| the one file that `postern backup` writes | **the backup file** | the tarball, the dump, the snapshot, the archive (in prose) |
| the settings file of the Docker install, beside `docker-compose.yml` | **`.env`** | the environment file, the config |
| Postern's web interface | **the Console** | the UI, the admin UI, the dashboard, the Gatehouse |
| one record that appeared, changed, was removed, came back, or got a new id | **a change** | an event, a diff, an update, a delta |
| what `get_changes` reads | **the changes Postern keeps** | the record (that is the record of agent requests), the record of changes, the change log, the history |
| how far an agent has read the changes, carried in the `cursor` field | **the position** | the cursor (in prose; `cursor` is the field name), the bookmark, the offset, the checkpoint |
| one of the two things an agent can ask to be told about: `changes.matched`, `connections.health` | **an event** | an event type, a topic, a channel, a trigger |
| Postern's message that tells an agent something it asked about happened | **a wake-up** | a notification, an alert, a push, a ping, a webhook |
| an agent that asks for wake-ups again and again, with `events/poll` | **ask on a timer** | poll (in prose: `poll` is how Postern checks a source), long-poll |
| a connection the agent holds open so Postern can send wake-ups on it, with `events/stream` | **an open stream** | a push channel, an SSE stream, a socket, a subscription |
| the `https` address an agent gives Postern to call | **a callback address** | webhook URL, callback URL, endpoint, receiver, hook |
| a callback address with its event and arguments, which Postern keeps and calls | **a saved request** | a subscription, a webhook, a registration |
| Postern's signed `POST` to a callback address | **a signed call** ("call" alone also means an agent's tool call: write "signed call" wherever both could be meant) | a delivery, a webhook, a hit, a ping |
| `intervalSeconds`: the fewest seconds between two wake-ups | **the interval** | rate limit, throttle, cadence, debounce, the poll interval |
| `health_word`: one connection's health in one word | **the health word** | health status, health state, status (`status` and `health` are other fields) |
| the dated versions of the MCP standard | **revision `2026-07-28`**, **an older revision** | MCP version, era, protocol version (in prose), the new protocol |
| an exact `https://host:port` origin the owner allows on a private network | **a private callback origin** | allowlisted origin, trusted host, exception |
| to have Plaid remove a bank's Item, so it stops and is no longer billed | **unlink** (the Console's verb) | cancel the Item, remove the Item, stop the Item, revoke the link (keep `revoke the link` where the Console prints it) |
| to state in the Console that you hold a copy of the vault key | **acknowledge** (the Console's and the boot banner's verb) | confirm the backup, mark as backed up, dismiss the banner |
| the 32 bytes that unlock the vault | **the vault key**: the Settings row is **Vault key**, its confirm asks `Acknowledge that you hold a copy of the vault key?`, and the boot banner prints `VAULT KEY IS NOT BACKED UP` | the encryption key, the secret key. **the master key** appears only where Postern itself prints it: one Settings string, shown on the Docker install only (`In Docker, the master key lives in the pci_master_key volume. …`), and the names `PCI_MASTER_KEY`, `PCI_MASTER_KEY_ID`, `PCI_MASTER_KEY_PATH`, `master.key` and `MasterKeyError`. Quote those as they are. Prose that already says "master key" changes when its page is next rewritten, not by a mass rename |
| the control under **Lifecycle** that deletes one connection and its cached rows | **Disconnect** | revoke |
| the control under **Lifecycle** that ends a credential and keeps its rows | **Revoke** (the button reads `Revoke all <n>`; on Home Assistant, `Remove token`) | disconnect (its own description says `Disconnects <sectors> …`: quote that as it is) |

## 2 · Words banned outright

| banned | why | use |
|---|---|---|
| publish / published (of a port) | reads as *made public*, the opposite of what it means for a port | opened to this computer |
| the box | jargon, and ambiguous with the machine you sit at | the machine Postern runs on |
| headless | most readers do not know it | a computer with no screen |
| quiesce | nobody says this | stop |
| idempotent | jargon | running it twice is safe |
| no-op | jargon | delete the sentence |
| opaque blob | jargon | unreadable |
| tenant | SaaS vocabulary; Postern has no tenants | delete |
| green / start green | not a word the Console shows | **ok** — the word the Console shows |
| drill / one-row drill | invented | row detail |
| detective rather than preventive | jargon | it records what happened; it never stops anything |
| egress | jargon | connect out |
| bring the Console to yourself | the banned lift-and-carry register | open it over SSH |
| poppy | a brand ink name; meaningless to a reader and to a screen reader | name the thing, or delete |
| simply, just, easy, don't worry, unfortunately, please note | softeners — R28, untouched by any amendment | delete |
| № · field guide · specimen · plate · the gate (as metaphor) · admission · the keeper · raising · bring one up · Fig. *n* | the founder's voice ruling, 2026-08-04 | plain English |

**Delete on sight, or reduce to one plain clause** — none of these changes a
reader's action, and the crypto detail belongs in `SECURITY.md`:
percent-encode · PID 1 · mDNS · CGNAT · KDF · S256 · RFC 9728 · PKCE-bound token
exchange · jsonb · oracle · constant-time · AES-256-GCM byte counts.

## 3 · Explained once, then reused verbatim

These carry a load a synonym would lose. Write the sentence once. Paste it
unchanged wherever it is needed. Do not improve it in one place only.

| term | the canonical sentence |
|---|---|
| **loopback / localhost / 127.0.0.1** | Only this computer can reach these addresses. Nothing on your Wi-Fi, and nothing on the internet, can. |
| **sector** | A sector is one area of your life: finance, mail, calendar, contacts, health, home. It is the smallest thing you can grant. |
| **MCP** | MCP is the standard way AI assistants connect to outside tools. Postern speaks it, so Claude, ChatGPT and Cursor connect the same way. |
| **tailnet** | Your tailnet is the private network Tailscale builds between the devices signed into your account. Nothing else can reach it. |
| **the key is shown once** | Postern cannot show you this key again. It keeps a scrambled copy it can check against, never the key itself. |
| **default-deny** | A new key can reach nothing until you tick a sector. |
| **the home folder** | Everything Postern keeps is in one folder, `~/.postern`: the database, the vault key and your settings. Only your user can read it. |
| **`settings.env`** | `settings.env` in the home folder holds every setting, one `KEY=VALUE` per line. Postern reads no setting from your shell. After an edit, run `postern restart`. |
| **the backup file is a secret** | The backup file holds the vault key. Whoever has it can open every credential in it. Keep a copy off this machine, somewhere private. |
| **other users of this machine** | Only your user can read the home folder and reach the database. The Console port is different: every user account on this machine can reach it, and it has no sign-in of its own. Do not run Postern on a machine whose other users you do not trust. |
| **the two volumes** (the Docker install only) | Docker keeps two storage areas outside the containers: your data, and the key that unlocks every account you connect. `docker compose down -v` deletes both, permanently. |
| **single-use setup token** | You can use a setup token one time. Postern uses it up when you press **Connect**. |
| **200 / 401 / 404** | 200 means it answered. 401 means it answered and wants a key. 404 means nothing is there. |
| **a curl command** | This prints only the three-digit answer code. Paste it into a terminal on your computer. |
| **bare origin** | The address only — `https://` and the machine name, with nothing after it. |
| **redirect URI** | The address the provider sends you back to after you approve. They match it exactly, character for character. |
| **scopes** | Permissions — the list of things your app may read. |
| **app-specific password** | This is a separate password, made just for Postern. Your real Apple password is never asked for and never stored — and pasting it here fails. |
| **push vs poll** | Your phone sends data to Postern when it decides to. Postern cannot ask for it, so there is no **Sync now** button. |
| **envelope** | Postern stores who sent it, the subject, the dates and the preview line. It never stores the message text. |
| **`.env`** | `.env` is the settings file of the Docker install, beside `docker-compose.yml`. The npm install does not read it. The leading dot makes it invisible in Finder and File Explorer. |
| **a hosted agent** | An AI app that runs on a company's servers, like claude.ai or ChatGPT. It can never reach your home network on its own. |
| **Certificate Transparency** | A public list of every secure-website certificate ever issued. Anyone can read it, and entries cannot be removed. |
| **fail-closed boot** | If Postern cannot open the vault at start-up, it refuses to start rather than starting broken. |
| **`raw`** | `raw` is the untouched copy of what the source sent. Its names, units and signs differ from the columns beside it. |
| **rows the source deleted** | rows the source has deleted — never "tombstone" |
| **Item / Link** | Item and Link are Plaid's words. An Item is one bank connection at Plaid. Link is Plaid's connect-your-bank window. |
| **key custody** | Either you hold the master key or Postern does. Which one it is decides half of this page. |
| **a wake-up** | A wake-up tells the agent that something it asked about happened. It never carries your data: the agent reads that itself, with its own key. |
| **MCP Events** | MCP Events is the part of MCP that lets Postern tell an agent that something happened. It exists only in MCP revision `2026-07-28`. |
| **the position** | A position marks how far the agent has read. Postern hands it out in the `cursor` field, and the agent passes it back unchanged. |
| **the health word** | The health word sums up one connection: `delivering`, `quiet`, `stopped`, `needs_person`, `paused` or `removed`. |
| **not real time** | Postern sees a change when it syncs a source, so nothing here is real time. |
| **Postern tries to tell** | Postern tries to tell the agent. It does not promise that the agent heard. |

## 4 · How this is enforced

- **W1** — any concept with two names in the built site fails review.
- **W9** — every quoted control traces to a `file:line` in `apps/web/src`, or to a
  dated witness for a third-party screen.
- A term added to column 1 of §1 must be added here **before** it is used, not
  after.
