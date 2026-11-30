# Capture via Wireshark Plugin

Depending on your workflow, you might prefer to directly work in Wireshark all
the time, instead of using the browser-based UI.

Before you start Wireshark, make sure you have [installed the Containershark
("cshargextcap") capture plugin](getting-started?id=optional-capture-plugin)
and then start Wireshark as usual.

## Wireshark "Capture" Screen

Wireshark's "capture" screen should now list two new capture interfaces ❶, but
we're only interested in the one named "**Docker host capture…**". In the
screenshot below we've hidden all other capture interfaces in order to show an
uncluttered picture by showing only "External Capture" interfaces ❷; you'll
usually see many more capture interfaces and plugins. (As this user
documentation focuses on Edgeshark, we won't detail the other plugins.)

![Wireshark Capture](_images/cs-ws-interfaces.png ':class=scrshot')

## Capture Dialog

![Capture dialog](_images/cs-docker-defaulttab.png ':class=scrshot')

To start your capture…

1. **click on the ⚙/"gear" icon** next to "Docker host capture…". This brings
   up the capture dialog.

   > [!WARNING] **Do not double-click on "Docker host capture…".** This will
   > _restart_ instead the previous capture, and if there wasn't one yet, it
   > will fail.

2. **enter the URL** of Edgeshark into the "Docker host URL" field:
   - on **Industrial Edge devices**, use the DNS name/IP address of your device
     and the reverse proxy path `/edgeshark`, such as
     `https://myied.my-company.com/edgeshark`.
   - on **Docker hosts**, use the DNS name/IP address of your host and port
     `5001`, such as `http://192.168.1.2:5001` (note HTTP, not HTTPS).
3. click or tap the **refresh** button right to the "Containers" selection. On
   Industrial Edge devices, the plugin may now ask you to [log in to the
   device](iedlogin).
4. **select the container** you want to capture from.
5. click or tap the **"Start"** button to start the capture (unless you need
   special proxy settings in which case you should have a look at the "Proxy"
   tab first).

> [!NOTE] Edgeshark on Industrial Edge devices requires an IED login: the
> capture plugin v1.1.0 or later asks you for your device username and
> password when refreshing the container list and when starting a capture, and
> then keeps the login in your OS keychain. Please see [Industrial Edge
> Login](iedlogin) for details.

<!-- -->
> [!NOTE] If you get an error after some time for failed certificate
> verification, your IED most probably uses a certificate your desktop system
> doesn't trust. Either make your system trust the IED's certificate, or check
> "Skip server certificate validation", which then also applies to logging in.

<!-- -->
> [!NOTE] On purpose, there's no automatic refresh because otherwise a
> non-responding IED or invalid URL will cause the dialog to initially hang for
> at lots of seconds before finally timing out and Wireshark doesn't support
> canceling operations from a capture dialog.

The "Proxy" and "Advanced" tabs offer further settings, such as the service
timeout and remembering your Industrial Edge device passwords; please see
[Capture Settings](https://siemens.github.io/cshargextcap/#/capture-settings) in
the cshargextcap manual.

## Live Capture

Wireshark now changes into its "main" view with the famous network packet
display. It might take a few seconds for Wireshark to start the capture plugin
and to connect to your remote container host or Industrial Edge device with its
Edgeshark capture service.

![live capture view](_images/wireshark-view.png ':class=scrshot')

Live captures can be stopped as usual by pressing the "stop" button in
Wireshark's toolbar.

A special feat (and feature) of Edgeshark is hiding behind the capture
properties button ❶ in Wireshark's status bar. Clicking or tapping it opens the
standard capture properties … but with some quite useful additional
information not offered by standard capture tools.

## Enhanced Capture Properties

Edgeshark is unique in that it enhances capture properties with details that
today's tools ignore, yet that are important for diagnosis in container systems.

![enhanced capture properties](_images/wireshark-capture-props.png ':class=scrshot')

- container-related information ❶ detailing, for instance, the container name.
  As a container's hostname is usually its unique ID as opposed to its (service)
  name, this is an important piece of information to keep with your captures.
- even when capturing form all network interfaces of a container simultaneously,
  the interface statistics ❷ still list the individual network interfaces. No ugly "all" mess without any interface differentiation.

## Restart Last Capture

Users can (re)start a new capture without going through the capture dialog by
simply double-clicking on the "Docker host capture…" item in Wireshark's
capture list.

The new capture session will capture from the same container and network
interface(s) as the previous session. This works also after restarting IE app
containers … and even after deinstalling and reinstalling an IE app. The reason
is that Edgeshark captures use the _name_ of a container (whenever possible) as
opposed to some transient Linux IP-stack identifier. If your Industrial Edge
device has ended your login session meanwhile, the plugin asks you to [log in
again](iedlogin).
