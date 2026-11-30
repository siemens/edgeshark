<!-- markdownlint-disable MD001 -->
# FAQ

## Industrial Edge Login

On Siemens Industrial Edge devices, Edgeshark requires an IED login for both its
web UI and capturing; please see [Industrial Edge Login](iedlogin).

### Error by extcap pipe, or "401 Unauthorized"

Capture plugin versions before 1.1.0 cannot log in to Industrial Edge devices,
so starting a capture either from Edgeshark's UI or from Wireshark fails with
"Error by extcap pipe" or "401 Unauthorized".

> [!ATTENTION] Please update to the [latest capture
> plugin](https://github.com/siemens/cshargextcap/releases/latest), v1.1.0 or
> later, which asks for your IED login when necessary.

### Opening the Edgeshark UI fails with "401 Unauthorized"

You aren't logged in to your Industrial Edge device. Either open Edgeshark via
its app tile in the IED user interface, or log in to the IED user interface
first and then navigate to `https://`_ied-address_`/edgeshark/`.

### Wireshark shows "⚠ login required – click Reload data"

You've cancelled the login dialog of the capture plugin. Click the _refresh_
button of the container list to log in again.

### Wireshark asks for my IED login every time

The capture plugin cannot use your OS keychain for keeping your device login,
such as on Linux systems without desktop keyring like Ubuntu on Windows (WSL).
See [Linux Without Desktop
Keyring](https://siemens.github.io/cshargextcap/#/iedlogin?id=linux-without-desktop-keyring)
for how to set up a keyring. On macOS, make sure to "Always Allow"
`cshargextcap` to use its keychain entry after plugin updates.

### No login dialog shows on Linux

The capture plugin needs `zenity` (or `qarma`, `matedialog`), or `kdialog` on
KDE Plasma desktops, for its login dialogs. Otherwise, logging in fails with "no
login dialog available: install zenity, or kdialog on KDE Plasma desktops".
Please install one of them using your distribution's package manager.

### I log in to my IED via single sign-on

For capturing, you need a local device user with a password, as the capture
plugin logs in like the device's login page does, using a username and
password.

### Capturing or logging in fails with certificate errors

Your IED most probably uses a certificate your desktop system doesn't trust.
Either make your system trust the IED's certificate, or tick "⚠INSECURE⚠ Skip
server certificate validation" in the plugin's capture configuration, which
then applies to logging in too.

## General

### Exposed host ports

Click or touch the action bar "burger" icon and then select the item "Open & Forwarding Host Ports".

### Exposed container ports

Click or touch a container badge in order to show the container's communication
details. These details will show a section titled "port forwarding".

### How does Edgeshark capture network traffic?

Edgeshark internally uses Wireshark's
[dumpcap](https://www.wireshark.org/docs/man-pages/dumpcap.html) tool for the
traffic capture itself. Edgeshark hides the technical obstacles of attaching
`dumpcap` to the virtual IP stacks of containers and streaming the capture
stream over a websocket connection.

Unfortunately, `tcpdump` and similar tools are unsuitable when capturing from
"all" network interfaces simultaneously, as they then bang all traffic together
as originating from a single "all" network interface. Nice hack, but often
unsuitable for deeper traffic analysis.

### Edgeshark or Ghostwire?

Admittedly, we messed that one up and need to take classes on branding.

- _Ghostwire_ is the discovery engine that also provides the user interface.
- _Edgeshark_ then is the name of the Industrial Edge app.
- wait, there's one thing more: _Packetflix_ is the packet capture streaming
  service.
- and then there's _Containershark_ ("cshargextcap"), the capture plugin for
  Wireshark.

### What is Packetflix?

_Packetflix_ is both the name of the network capture streaming service as well
as of the `packetflix:` URL scheme for starting Wireshark capture sessions from
a web browser.

### There's a Typo in Gostwire

Not necessarily. The new version 2 of network discovery engine is nicknamed
"Gostwire" instead of "Ghostwire" because it is implemented in
[Go](https://golang.org/).
