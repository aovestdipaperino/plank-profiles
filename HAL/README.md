# HAL, a plank mail and calendar profile

Run it:

    plank --profile aovestdipaperino/plank-profiles:HAL

The first launch asks before installing it into `~/.plank/profiles/hal/`;
after that the same command, or `plank --profile hal`, starts it directly.
Change it from inside a session with `/edit-profile`, and remove it with
`rm -rf ~/.plank/profiles/hal`.

## The model

HAL recommends the `nemochonk-nano` engine, NemoChonk-Nano-95B-A7B. When it is
already on disk (`plank --model nemochonk-nano` has fetched it once), `--profile
hal` runs on it instead of your default; otherwise it uses the usual model and
says so, and never downloads it on your behalf. A `--model` on the command
line always wins. The engine needs plank 8.0.6 or later.

## The mail server

HAL's mail tools come from Softeria's
[`ms-365-mcp-server`](https://github.com/Softeria/ms-365-mcp-server), pinned to
0.156.2 and started through `npx`, so it needs Node.js but no install step and
no Azure app registration: it signs in with Softeria's own. Its tools are
limited by `--enabled-tools` to eleven mail tools, and because it requests only
the permissions its enabled tools need, the token covers `Mail.ReadWrite` and
never `Mail.Send`. `--extra-scopes User.Read` adds read access to the signed-in
profile, which the server's own `verify-login` check needs.

Sign in once, in a terminal, **with the same filter** (without it the sign-in
would ask for every permission the server knows, sending included):

    MS365_MCP_TENANT_ID=consumers npx -y @softeria/ms-365-mcp-server@0.156.2 \
      --enabled-tools '^(list-mail-messages|list-mail-folders|list-mail-child-folders|list-mail-folder-messages|get-mail-message|list-mail-attachments|update-mail-message|create-draft-email|create-reply-draft|move-mail-message|create-mail-folder)$' \
      --extra-scopes User.Read \
      --login

It prints a code and a Microsoft address; open the address, enter the code,
and approve. `MS365_MCP_TENANT_ID=consumers` is for a personal Outlook.com or
Hotmail account; for a work or school account, drop it and add `--org-mode` in
both this command and `.mcp.json`.

## What HAL can and cannot do

The `tools.builtin` allow-list gives HAL seven builtins — `read`, `more`,
`glob`, `search`, `ask`, `google_search` and `visit_page` — and withholds every
other one, `bash`, `edit` and `write` included. It reads files it is pointed
at, can search the web and open pages (through plank's built-in obscura
browser), and cannot run a shell or change your working tree.

Web access next to a mailbox is a leak path worth knowing about: a crafted
email could ask HAL to open a link carrying the contents of other messages in
its address. HAL's prompt forbids putting mail content into searches or
addresses and tells it to ignore requests found inside mail, but that is a
rule for the model, not a limit the tools enforce. If that trade-off is wrong
for you, remove the two web tools from `tools.builtin` in your installed copy
with `/edit-profile`.

The allow-list governs **builtins only**. Every tool the mail server exposes is
available to HAL regardless of what is listed here, so the mail limits come
from the server and the prompt:

- **Enforced by the server:** no sending (no send, reply or forward tool, and
  the token lacks `Mail.Send`) and no deleting (no delete tool).
- **Asked of HAL by its prompt, not enforced:** moving only to
  `HAL-processed`, and changing only the read flag when updating a message.
  `move-mail-message` accepts any folder, so a move to Deleted Items is
  possible if HAL disobeys its prompt.
