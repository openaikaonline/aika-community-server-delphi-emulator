# Aika-Emulator

A server emulator for the MMORPG **Aika Online**, written in Delphi.

## Layout

- `AuthServer/` - authentication server (`AuthServer.dpr`)
- `WebServer/` - web server (`WebServer.dpr`) and `WebServer/sql/aika_db.sql`
- `Config.ini`, `WebServer/Config.ini` - configuration files
- `LICENSE` - GNU General Public License v3.0

## Requirements

- Delphi Community Edition (10.2 or newer) to edit and build the sources
- MySQL Server and MySQL Workbench

## Setup

1. Create a database named `aika_db` and import `WebServer/sql/aika_db.sql`.
2. Start `WebServer`.
3. Start `AuthServer`.
4. Download the Aika client and update its `SL.bin`. The original author shared
   a client link on Google Drive; that link is not maintained here.

The original README also mentions a `GameServer`; that project is not included
in this copy.

## Published copy

- The MySQL passwords in `Config.ini` and `WebServer/Config.ini` were replaced
  with `CHANGE_ME`.
- The original `WebServer/themu.pem` private key was deliberately excluded.
- See [NOTICE.md](NOTICE.md) for provenance.

## License

GNU General Public License v3.0 - see [LICENSE](LICENSE).
