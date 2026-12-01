# Odoo Receipt Bridge

Fetch confirmed orders from an Odoo eCommerce store and print receipts on an
ESC/POS receipt printer (Epson type, for example MUNBYN). The tool is one
standalone Python script. It needs only the Python standard library.

It works with Odoo Online (odoo.com) and Odoo 17 to 20, and it prints over
LAN (TCP 9100), raw USB, a device file, CUPS, or a Windows RAW port.

![Screenshot of the web interface](docs/odoo-receipts-test.png)

## What it does

- Polls the store for new confirmed website orders and prints a receipt for
  each one, automatically.
- Prints a receipt on demand, by order name or number, from the command line
  or from a button inside the Odoo backend.
- Prints a customer receipt with the products, the variants, the custom
  attribute values, the totals, and an optional CODE128 barcode of the order
  number.
- Prints a packing list for internal use: the order number at the top, then
  each item with a check square that the packer can tick, and the variant
  labels underneath the item.
- Gives the receipt a left margin in characters, for printers that crop the
  first columns.

## Requirements

- Python 3.9 or later.
- An Odoo user with the API key permission and read access to Sales. Use an
  API key, not a password. Odoo Online requires an API key.
- A receipt printer that speaks ESC/POS. The `net` transport (TCP 9100) is
  recommended. It is two-way, so the `status` command works.
- Optional: `pyusb`, for the direct USB transport.

## Quick start

```bash
python odoo_receipt.py init            # write a config file with defaults
# Edit ~/.config/odoo-receipt/config.json: url, db, user, api_key, printer
python odoo_receipt.py check          # test the Odoo login and the printer
python odoo_receipt.py orders         # list the most recent eCommerce orders
python odoo_receipt.py print S00042 --text   # preview the receipt on screen
python odoo_receipt.py print S00042         # print the receipt
python odoo_receipt.py print S00042 --internal   # print the packing list
python odoo_receipt.py poll --interval 30   # print every new order
```

## Configuration

The config file is at `~/.config/odoo-receipt/config.json`. Environment
variables and command line options override it. Put the command line options
before the subcommand: `python odoo_receipt.py --dry-run poll --once`.

Environment variables: `ODOO_URL`, `ODOO_DB`, `ODOO_USER`, `ODOO_API_KEY`
(or `ODOO_PASSWORD`), `PRINTER_TRANSPORT`, `PRINTER_TARGET`, and
`ODOO_STATE_PATH` (the poll state file).

Odoo connection:

- `url`: the base URL, for example `https://myshop.odoo.com`.
- `db`: the database name. On Odoo Online it is usually the shop subdomain.
- `user`: the login email of the API user.
- `api_key`: the API key of that user.
- `api`: `jsonrpc` (default) or `json2` (experimental, Odoo 19 and later).

Order selection:

- `only_website`: `true` prints only orders that come from the website.
- `states`: the order states that print. Default: `["sale", "done"]`.
- `batch`: how many orders one poll cycle reads at most.

Printer:

- `printer.transport`: `net` (recommended), `usb`, `dev`, `cups`, `win`, or
  `none`.
- `printer.target`: for LAN, the printer IP with port, for example
  `192.168.1.50:9100`. Print a self-test page on the MUNBYN (hold FEED while
  you power on) to find the IP.

Receipt:

- `receipt.width`: 48 for 80 mm paper, 32 for 58 mm paper.
- `receipt.left_margin`: blank space on the left, in characters. Set it to
  2 to 4 when the print is cropped on the left edge.
- `receipt.shop_name`, `receipt.shop_address_lines`, `receipt.shop_phone`:
  the receipt header.
- `receipt.footer_lines`: the receipt footer.
- `receipt.price_mode`: `total` (with tax) or `subtotal` (without tax).
- `receipt.show_unit_price`: `true` prints the unit price under each item.
- `receipt.show_notes`: `true` prints the order note lines.
- `receipt.show_barcode`: `true` prints the order number as a CODE128 barcode.
- `receipt.decimal_comma`: `true` for a decimal comma, for example on
  Belgian receipts.
- `receipt.timezone`: for example `Europe/Brussels`. Odoo stores dates in
  UTC; the receipt shows local time.
- `receipt.internal_receipts`: `off` (default), `add`, or `only`. Controls the
  packing list during the poll. `add` prints the packing list after each
  customer receipt. `only` replaces the customer receipt with the packing
  list.

## Commands

| Command | What it does |
| --- | --- |
| `init` | Write a config file with default values. |
| `check` | Test the Odoo login, the user rights, and the printer. |
| `orders` | List the most recent eCommerce orders. |
| `print ORDER [ORDER ...]` | Print the receipt for one or more orders. |
| `print --internal` | Print the packing list instead of the customer receipt. |
| `print --text` | Show the receipt on screen. Print nothing. |
| `poll` | Watch for new orders and print them. |
| `poll --once` | Run one poll cycle, then exit. |
| `poll --backfill N` | Print the last N confirmed orders now. |
| `test` | Print a test receipt with two sample variant products. |
| `test --internal` | Print a test packing list. |
| `status` | Read the printer status (net and usb transports). |
| `serve` | Run the local bridge for the button in the Odoo backend. |

The bridge is a full web interface with login. Accounts are stored in
`~/.config/odoo-receipt/users.json` next to the config file, with
pbkdf2-hashed passwords: a random salt per user plus a server-wide pepper
(`pepper.txt` in the config folder, or the `ODOO_RECEIPT_PEPPER`
environment variable). Keep the pepper file out of backups you do not
control; without it the hashes cannot be verified.

Roles:

- **POS** — the orders page and printing only.
- **Admin** — also the System settings page: user management, printer
  settings, the Odoo connection, the receipt layout, and the poll
  options. It edits the same config file the command line reads.

On the first start with no user file, the bridge serves a quickstart
page: create the admin account, connect to Odoo, connect a printer
(Autodetect scans likely LAN hosts for an ESC/POS reply on port 9100),
or skip with "Not now" and finish later in the settings. The quickstart
page prefills the fields with the current config file values, and an
admin can run the wizard again any time with the red "Re-run setup
wizard" button on the System settings page (`POST /setup/reset`). The
web UI follows the system light/dark theme automatically, with a toggle
button in the navigation bar to override it (kept in the browser's
localStorage).

Bridge HTTP endpoints: the pages `GET /` (orders), `GET /archived`
(archived orders), `GET /login`,
`GET /quickstart`, `GET /settings` (admin), and the JSON API
`GET /health`, `GET /orders`, `GET /order`, `POST /login`, `POST
/logout`, `POST /print`, `POST /printed`, `POST /archived`, `POST
/quickstart/admin`,
`POST /quickstart/odoo`, `POST /quickstart/printer`,
`POST /quickstart/detect`, `POST /settings` (read), `POST
/settings/printer|odoo|receipt|poll`, `POST /users/add|password|role|
delete`, `POST /setup/reset` (admin). The browser session is an HttpOnly
cookie; the Odoo userscript
keeps using the `X-Print-Token` header.
Common options before the subcommand: `--config`, `--url`, `--db`, `--user`,
`--api-key`, `--transport`, `--target`, `--width`, `--margin`, `--dry-run`.

## Tests

The repo ships a test suite in `tests/` that runs on every push and pull
request (and nightly) via GitHub Actions:

- `tests/test_auth.py` — unit tests for the password hashing (salt +
  pepper, PBKDF2 rounds), session expiry and destruction, the user store,
  and the pepper file handling.
- `tests/test_e2e.py` — end-to-end tests that start the real web server
  against a fake Odoo JSON-RPC server and a fake ESC/POS printer:
  quickstart flow, config prefill, admin/POS role separation, wizard
  re-run, settings save, logout revocation, and security checks (no
  secrets in responses, hashes only in the user file, anonymous access
  redirected).

Run them locally with:

```bash
python tests/test_auth.py
python tests/test_e2e.py
```

## How the poll works

The poll uses an id watermark and a list of printed order names in the state
file (`~/.local/state/odoo-receipt/state.json`). The first run sets the
watermark and prints nothing. New confirmed website orders print from then
on. A manual `print` records the order as printed, so the poll does not
print it again.

## The button inside Odoo

Odoo Online does not accept custom Python modules, so the button is a
Tampermonkey userscript that talks to a local bridge:

1. Start the bridge on the machine next to the printer:
   `python odoo_receipt.py serve`. On the first start it generates a token
   and writes it to the config file.
2. Install Tampermonkey in the browser. Create a new script. Copy the code
   from `tampermonkey/odoo-receipt-button.user.js` into it. Replace the
   placeholder in `BRIDGE_TOKEN` with the token from the bridge output. Add
   an extra `@match` line if the store does not run on odoo.com.
3. Open a sale order in Odoo. The panel shows at the bottom right. It fills
   in the order number of the open record. Press Print, or tick
   "Packing list" first to print the packing list.
4. Chrome asks once for permission to reach the local network. Allow it for
   the Odoo domain.

The bridge also serves a small web page at `http://127.0.0.1:8765/` for
printing without the userscript. The page lists the most recent orders,
with a Receipt and a Packing list button next to each one, plus a Refresh
button and a field to print by reference. The list and the print calls use
the same token as the browser button.

The list tracks the receipt and the packing list separately. Two status
columns, Receipt and Packing, show whether each one was printed, and you
can click a status to toggle it by hand (for example after a paper jam,
to make the poll print the order again). The state file stores both in
`printed` and `printed_internal`.

The Hide dropdown hides orders where the receipt or the packing list was
printed, or where both were printed. The Sort dropdown orders the list by
date or by order number, ascending or descending.

Filters for the order state and the number of orders to show, and a
website-only toggle, work as before. All of these view settings (show,
state, website, hide, sort) are remembered in the browser's localStorage,
so the list opens the way you left it.

Each row also has an Archive button. Archived orders move to the separate
Archived page (`GET /archived`, also in the navigation menu) and leave the
main list; there they get an Unarchive button. The archived names are
stored in the state file under `archived`.

After an action on the page — a print, a status toggle, an archive — the
affected row updates in place. The list is not rebuilt and the page does
not scroll back to the top; only the Refresh button, or a change of the
server-side filters (show, state, website), fetches again.

Each row also has a Details button. It expands the row and shows the
order items with their quantity, the variant labels (for example
`Assembly: Kit` or `Type: Soldered`), the attribute values that do not
create a variant, and the custom attribute values, loaded on demand so
the list stays fast.

Endpoint parameters for `GET /order?ref=NAME_OR_ID`: none. It returns the
items with the variant labels as JSON, token required.

Endpoint parameters for `GET /orders`: `state` (comma-separated order
states, default: the states from the config), `limit` (1 to 500, default
50), `website=0` to include orders that do not come from the website, and
`archived=1` to list only archived orders (ignoring the website filter and
the configured states). Each order in the response carries `printed`,
`printed_internal`, and `archived` flags. Archived orders are excluded
from the normal list.

`POST /archived` takes `{"ref": "S00042", "archived": true}` and returns
`{"ok": true, "order": "S00042", "archived": true}`. `POST /print` returns
`{"ok": true, "order": "S00042", "kinds": ["receipt"]}` — the kinds that
were printed, so the page can mark both status columns when the
`internal_receipts` setting is `add`.

## Run the poll as a service (Linux)

```ini
[Unit]
Description=Odoo receipt poller
After=network-online.target

[Service]
ExecStart=/usr/bin/python3 /opt/odoo-receipt-bridge/odoo_receipt.py poll --interval 30
Restart=always
User=printer

[Install]
WantedBy=default.target
```

On Windows, use Task Scheduler with the `poll` command.

## Docker

The repo has a `Dockerfile` and a `docker-compose.yml`, so you can self-host
the bridge as a container. The image is small: the script needs only the
Python standard library. **Running it with Docker Compose is the
recommended setup**: it keeps the config and state in bind-mounted
directories and survives rebuilds and updates.

Prebuilt multi-arch images (linux/amd64 and linux/arm64) are published on
GHCR: a `nightly` build runs every night, and every `v*` tag (for example
`v1.0`) publishes `1.0`, `1.0.x`-style version tags and `latest`:

```bash
docker pull ghcr.io/fred-corp/odoo-receipt-bridge:latest
```

### Two modes: poll or serve

The container runs in one of two modes, picked by the command:

- **Poll mode** (the default, `poll --interval 30`): the container polls
  Odoo on a timer and prints every new confirmed order automatically. No
  web interface, no port to expose. This is the "headless" setup.
- **Serve mode** (`serve --bind 0.0.0.0 --port 8765`): the container runs
  the web interface — the login page, the orders page, the settings, the
  quickstart wizard — and the Odoo backend button. Orders are printed from
  the web UI or the button; nothing prints automatically.

Pick one mode per container. To have both the automatic poll and the web
interface, run two containers from the same image sharing the same
`./config` and `./state` directories.

### Run with Docker Compose (recommended)

The bundled `docker-compose.yml` defaults to **poll mode**. Edit the
environment values, then:

```bash
mkdir -p config state
docker compose up -d
docker compose logs -f          # watch the poller
```

`config/` and `state/` are bind-mounted, so the config file, the user
accounts, and the poll watermark survive rebuilds. To write the initial
config file with defaults:

```bash
docker compose run --rm odoo-receipt-bridge init
# then edit config/config.json
docker compose restart
```

To run the **web interface** instead of the poll, switch the service to
serve mode by adding a `command` and a `ports` mapping:

```yaml
services:
  odoo-receipt-bridge:
    image: ghcr.io/fred-corp/odoo-receipt-bridge:latest
    restart: unless-stopped
    command: serve --bind 0.0.0.0 --port 8765
    ports:
      - "8765:8765"              # LAN-reachable web UI
      # - "127.0.0.1:8765:8765"  # or: host-only, e.g. behind a proxy
    volumes:
      - ./config:/config
      - ./state:/state
    environment:
      ODOO_URL: https://myshop.odoo.com
      ODOO_DB: myshop
      ODOO_USER: api-user@example.com
      ODOO_API_KEY: replace-me
      PRINTER_TRANSPORT: net
      PRINTER_TARGET: 192.168.1.50:9100
      ODOO_STATE_PATH: /state/state.json
```

Then `docker compose up -d` and open `http://<host>:8765/`. The
`--bind 0.0.0.0` is required: inside the container the default bind is
`127.0.0.1`, which no port mapping can reach. On the first start the
quickstart wizard asks you to create the admin account; the environment
variables pre-seed the Odoo and printer settings.

To run **both modes**, add a second service with the same image, volumes,
and environment but the default (poll) command — for example name it
`odoo-receipt-poller` — and keep `ports` only on the serve service.

### Run with plain Docker

```bash
docker pull ghcr.io/fred-corp/odoo-receipt-bridge:latest

# poll mode (the default command):
docker run -d --name odoo-receipt-bridge \
  -e ODOO_URL=https://myshop.odoo.com \
  -e ODOO_DB=myshop \
  -e ODOO_USER=api-user@example.com \
  -e ODOO_API_KEY=... \
  -e PRINTER_TRANSPORT=net \
  -e PRINTER_TARGET=192.168.1.50:9100 \
  -e ODOO_STATE_PATH=/state/state.json \
  -v receipt-config:/config \
  -v receipt-state:/state \
  ghcr.io/fred-corp/odoo-receipt-bridge:latest

# serve mode (web UI):
docker run -d --name odoo-receipt-bridge \
  ...same env vars and volumes... \
  -p 8765:8765 \
  ghcr.io/fred-corp/odoo-receipt-bridge:latest \
  serve --bind 0.0.0.0 --port 8765
```

The entrypoint always passes `--config /config/config.json`, so mount a
volume (or a directory) on `/config` to keep the config. The default command
is `poll --interval 30`. Any arguments after the image name replace the
command, for example:

```bash
docker run --rm -it ...same env vars... odoo-receipt-bridge check
docker run --rm -it ...same env vars... odoo-receipt-bridge orders
docker run --rm -it ...same env vars... odoo-receipt-bridge print S00042 --text
```

### The bridge button in Docker

In serve mode the same web server also serves the Odoo backend button (the
Tampermonkey script). The endpoint is protected by the bridge token in
`config/config.json`. To keep the button reachable only from the Docker
host, map `127.0.0.1:8765:8765` instead of `8765:8765`.

### Printer notes

- `net` (TCP 9100) is the natural transport in a container. The printer
  must be reachable from the container network, which is the case for a
  LAN printer on the default bridge network.
- `usb` and `dev` need access to the USB or printer device; pass it with
  `--device /dev/usb/lp0` (and `privileged: true` for raw USB), but prefer
  `net` in Docker.
- `cups` and `win` do not apply inside the container. Print through the
  CUPS or Windows host with the `net` transport instead.
- Set `receipt.timezone`, because the container runs in UTC by default.

## Notes on the Odoo API

- The default `jsonrpc` backend works through Odoo 20 and on Odoo Online
  today. Odoo plans to remove `/jsonrpc` for Online databases in v21.1
  (winter 2027).
- The script includes an experimental `json2` backend for Odoo 19 and
  later. It uses the API key as a bearer token. Verify the request format
  against the Odoo documentation before you rely on it.
- Product variants come from the order line product (`product.product`) and
  its `product_template_attribute_value_ids` records. Attribute values
  that do not create a variant (for example a kit/soldered option with one
  stock item) come from the order line field
  `no_variant_attribute_value_ids`. Custom attribute values are read from
  the order line, when the Odoo version has the field.
- Odoo 17 and later store the chosen non-variant attribute values on the
  order line field `product_no_variant_attribute_value_ids`, and the
  free-text custom values in `product_custom_attribute_value_ids` (a
  one2many to `product.attribute.custom.value`). The tool reads both new
  field names and the Odoo 16 names, so it works on Odoo 14 to 20 and on
  Odoo Online.
- Receipts and packing lists show the product template name, without the
  variant suffix in parentheses (for example `SSD1306 128x64 OLED`). The
  variant labels underneath the item carry that information instead.

## Project layout

- `odoo_receipt.py` — the complete tool: Odoo client, receipt rendering,
  ESC/POS output, printers, poll, bridge, and commands.
- `auth.py` — user accounts, password hashing (salt + pepper), sessions.
- `web_pages.py` — the HTML pages of the bridge web interface.
- `tampermonkey/odoo-receipt-button.user.js` — the userscript for the
  button in the Odoo backend.
- `docs/research-notes.md` — the research report behind the design, with
  sources.

---

## License & Acknowledgements

Made with ❤️, lots of ☕️, and lack of 🛌  
Published under CreativeCommons BY-SA 4.0

[![Creative Commons License](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)](http://creativecommons.org/licenses/by-sa/4.0/)  
This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).
