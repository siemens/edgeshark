# Industrial Edge Login

On Siemens Industrial Edge devices, Edgeshark is only reachable via the
device's reverse proxy at `https://`_ied-address_`/edgeshark/`. The device
requires you to log in for **both** Edgeshark's web UI and capturing, using your
device username and password, just as for the device's own user interface.

## Web UI

Open Edgeshark by clicking on or touching its app tile in the IED user
interface: as you're already logged in to your device, the Edgeshark UI shows
right away. You can also navigate your browser directly to
`https://`_ied-address_`/edgeshark/`, but only after logging in to the IED user
interface; otherwise, the device refuses with "401 Unauthorized".

## Capturing

Wireshark doesn't share your web browser's device login. Instead, the
[Containershark capture plugin](getting-started?id=optional-capture-plugin)
("cshargextcap") logs in to your device on its own, asking you for your device
login when necessary. This needs **cshargextcap v1.1.0 or later**; older plugin
versions fail with "401 Unauthorized" or "Error by extcap pipe" instead.

```mermaid
sequenceDiagram
    actor user
    participant wireshark as Wireshark<br/>with cshargextcap
    participant ied as Industrial Edge device<br/>«reverse proxy»
    participant edgeshark as Edgeshark

    user->>wireshark: start capture
    wireshark->>ied: GET /edgeshark/...
    ied-->>wireshark: 401 (login required)
    wireshark->>user: login dialogs
    user-->>wireshark: username, password
    wireshark->>ied: log in
    ied-->>wireshark: device login
    wireshark->>ied: GET /edgeshark/... with device login
    ied->>edgeshark: GET /...
    edgeshark-->>wireshark: capture stream
```

The plugin asks for your device login:

- when [capturing from Edgeshark's web UI](capture-ui): when the capture starts.
- when [capturing in Wireshark](capture-extcap): when you click the _refresh_
  button of the container list, and when you start a capture.

Once logged in, the plugin doesn't ask again until the device ends your login
session.

### Login Dialogs

The plugin shows its "Edgeshark Industrial Edge Device Login" dialogs one after
another:

1. **Username**, prefilled with the username you used last for this device.
   This dialog also shows the device's message, such as how many login
   attempts remain after a wrong password.
2. **Password**.
3. **Verification code**, only when the device asks for one (two-factor
   authentication).

When you **cancel** a dialog, the container list in Wireshark shows only "⚠
login required – click Reload data", and a starting capture fails. Stopping a
capture in Wireshark also closes any open login dialog.

> [!NOTE] If you log in to your device only through single sign-on (an external
> identity provider), you need a local device user with a password for
> capturing: the plugin logs in like the device's login page does, using a
> username and password.

### Staying Logged In

The plugin keeps your device login in your OS keychain – the desktop's keyring
on Linux, the login keychain on macOS, and the Credential Manager on Windows –
and uses it for all further refreshes and captures, also in other Wireshark
windows. Devices end login sessions after some time; the plugin then asks you
again, already shortly before a session expires to keep captures from failing.

Tick **Remember Industrial Edge device passwords** in the "Advanced" tab of the
plugin's capture configuration to have the plugin also keep your password in
the OS keychain. It then logs in again without asking whenever the device has
ended your login session. Verification codes are never stored. This option is
off by default.

### Linux

- The login dialogs need `zenity` (or its look-alikes `qarma` or
  `matedialog`), or `kdialog` on KDE Plasma desktops. The `.rpm` package
  installs `zenity` on GNOME desktops automatically; the `.deb` package only
  suggests `zenity` or `kdialog`.
- On Linux systems without desktop keyring, such as Ubuntu on Windows (WSL),
  the plugin asks for your device login at every refresh and capture start.
  See [Linux Without Desktop
  Keyring](https://siemens.github.io/cshargextcap/#/iedlogin?id=linux-without-desktop-keyring)
  for how to set up a keyring.

### Device Certificates

Industrial Edge devices often use certificates that your desktop system doesn't
trust, so that connecting fails for both capturing and logging in. Either make
your system trust the device's certificate, or tick "⚠INSECURE⚠ Skip server
certificate validation" in the plugin's capture configuration, which then
applies to logging in too.

> [!TIP] For all the details, such as where exactly the plugin stores your
> logins and how to delete them, please see [Logging in to Industrial Edge
> Devices](https://siemens.github.io/cshargextcap/#/iedlogin) in the
> cshargextcap manual.

## CLI

The [csharg CLI](capture-cli) doesn't log in to Industrial Edge devices, so it
cannot capture from Edgeshark on devices requiring a login.
