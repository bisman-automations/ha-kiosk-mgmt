# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.3] - 2026-12-04

### Changed

- **Steadier tests.** The test that opens the sidebar page in a real browser now waits up to 30 seconds for it to load instead of 10, so a slow test machine no longer fails it. Nothing changes in Home Assistant.

## [0.2.2] - 2026-11-27

### Changed

- **The Kiosk Mgmt page opens faster.** Your browser now keeps the page's script instead of downloading it again every time you open it. After an update it loads the new one.

## [0.2.1] - 2026-11-27

### Security

- **Debug logs no longer contain a way into the tablet.** The address of the embedded admin page carries a session that opens the tablet for up to 12 hours, and debug lines logged that whole address. They now show only the tablet's own path, so a log attached to an issue can't be used to open the tablet.

## [0.2.0] - 2026-11-27

### Security

- **The tablet's page is kept apart from Home Assistant.** The admin page shown in the panel ran as part of Home Assistant, so anything on a tablet's page, or on a device on your network pretending to be a tablet, could have used your Home Assistant login. It now runs in a sandbox, in the panel and anywhere else it's opened: it can't see your Home Assistant login or storage, and it can't do anything in Home Assistant as you.
- **Kiosk Mgmt signs its links with a key of its own.** It used to borrow the key Home Assistant uses for its own temporary links. It now keeps a random key in its own storage and leaves Home Assistant's alone.

### Changed

- **Log in each time you open a tablet.** Because of the sandbox, the tablet's page can't keep your tablet login once you open the tablet again or reload it.
- **Open tablet directly** replaces **Open in new tab**. It opens the tablet's own address on your home network instead of the page through Home Assistant.
- The panel's link to a tablet now works for 12 hours. Opening the tablet again, or **Retry**, gets a new one.

## [0.1.10] - 2026-11-22

### Fixed

- **A removed tablet comes back properly.** If you removed a tablet with the Remove kiosk action and Kiosk Mgmt then found it again, its Connectivity and Last seen sensors stayed unavailable until Home Assistant restarted. They now come back as soon as the tablet is found.

### Changed

- **Less work when other devices change.** Kiosk Mgmt used to look through Home Assistant's device list, and check every tablet it found there over the network, whenever any device in your home changed. It now only looks when an ESPHome device that is a Kiosk Satellite is added or changes something Kiosk Mgmt reads (its name, address, MAC, manufacturer or model). Renaming a tablet in Home Assistant no longer sets off a check either.

## [0.1.9] - 2026-11-21

### Changed

- **Ruff 0.17.6.** Linting uses the current Ruff release. Nothing changes for you.

## [0.1.8] - 2026-11-20

### Fixed

- **Refresh does what it says.** Refresh only checked each tablet again in the background, so the page in the panel stayed as it was and the button seemed to do nothing. It now also loads the tablet's page again, including after a "Can't load the admin page" message. The button reads **Refreshing…** while it works, and if Home Assistant refuses or fails, the panel says why instead of nothing happening.

## [0.1.7] - 2026-11-18

### Fixed

- **The sidebar check waits until a tablet's login page has finished loading.** It used to read the page while it still said it was starting, and could fail even though the tablet was fine.

### Changed

- Test tools for this release: Ruff 0.17.5, pre-commit hooks v6.0.0, pytest-homeassistant-custom-component 0.13.375 (Home Assistant 2026.10.4), and GitHub Actions major version 7.

## [0.1.6] - 2026-11-17

### Fixed

- **Home Assistant no longer waits on a file while you open a tablet.** The sidebar used to read a script from disk on Home Assistant's main loop every time it opened a tablet's admin page. That script is now read once, in the background, when Kiosk Mgmt starts, and reused after that. If it can't be read, the page says Kiosk Mgmt needs reinstalling instead of failing silently. Raised in the review for the default HACS list.
- **Nothing else waits on the disk either.** A check of the whole integration moved the remaining on-demand imports to load with Kiosk Mgmt. The connection to a tablet's self-signed certificate now reuses Home Assistant's own ready-made secure connection settings instead of building new ones.

### Changed

- Ruff 0.17.5 for the lint checks and pre-commit.

## [0.1.5] - 2026-11-15

### Changed

- **A lighter panel.** The sidebar panel used to draw itself again on every change anywhere in Home Assistant, although it shows none of them. It now draws only when something on it changes.
- **Ready for Home Assistant 2026.12.** Checked against its development version; one test now reaches Home Assistant's repairs the supported way.

## [0.1.4] - 2026-11-13

### Fixed

- **A sharper icon.** The tablet icon is now drawn at the sizes Home Assistant expects, with a version for dark mode.

## [0.1.3] - 2026-11-13

### Changed

- **Smoother updates.** Each kind of entity now tells Home Assistant how many updates it can take at once, as Home Assistant recommends. Nothing changes in how anything looks or works.

## [0.1.2] - 2026-11-11

### Added

- Debug logging for each request the sidebar sends to a tablet, and for the
  error when a tablet cannot be reached. Passwords and login tokens are not
  written to the log.

### Fixed

- The sidebar shows the whole Kiosk Satellite admin page. The embedded page
  fills the tab on a desktop and on a phone, instead of stopping after the
  logo.
- Logging in from the sidebar works with the tablet's password. The tablet's
  own login token is passed through to the tablet. It used to be removed on
  the way, the tablet answered 401, and the page stayed on the login card.
- Scripts, styles and live updates from the tablet load through Home
  Assistant, including websockets. A cookie set by the tablet stays on this
  page. If part of the page still fails, the tab says whether Home Assistant
  or the tablet refused it.

## [0.1.1] - 2026-11-10

### Added

- Pin a Kiosk Satellite's self-signed certificate the first time it connects,
  and check that fingerprint on later connections. The fingerprint is shown
  when you add or reconfigure a tablet. Verify SSL certificate stays
  available for a certificate signed by an authority Home Assistant already
  trusts.
- Open each tablet's admin page through Home Assistant, so the sidebar can
  show it when the tablet's certificate is self-signed. The page is loaded
  only for an administrator. Open in new tab uses that same proxied page.

### Changed

- Tablets that had certificate checking turned off are pinned the next time
  they answer, instead of skipping the certificate check.

### Fixed

- Adding or reconfiguring a tablet that uses Kiosk Satellite's own
  certificate no longer stops with a message to turn off Verify SSL
  certificate.
- The sidebar tab no longer stays blank when the browser will not load the
  tablet's admin page directly. If the proxied page does not load, the tab
  explains that and offers a retry and a direct link.

## [0.1.0] - 2026-11-10

### Added

- Discover Kiosk Satellite tablets from their own mDNS advertisement and from
  ESPHome devices already in Home Assistant, and confirm each one by reading
  its admin health page.
- An administrator sidebar, Kiosk Mgmt, with one tab per tablet. The tab
  embeds the remote admin page, or explains when the browser will not
  (mixed content, or a certificate the browser has not trusted yet).
- Connectivity and last seen for each tablet, and options to add a tablet by
  address, choose HTTP or HTTPS, and turn certificate checking on or off.
- Ignore or remove a tablet. An ignored tablet stays hidden when it is
  discovered again.

[0.2.3]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.10...v0.2.0
[0.1.10]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/bisman-automations/ha-kiosk-mgmt/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/bisman-automations/ha-kiosk-mgmt/releases/tag/v0.1.0
