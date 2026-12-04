# Contributions are always welcome!

## Did you find a bug?

* Ensure the bug was not already reported by searching the open issues of this
  repository.
* Check the closed issues for solutions to problems other users had.
* If you're unable to find an issue addressing your problem, open a new issue.
* Be sure to include a clear title and a clear description, log files,
  screenshots and/or code samples so that we can understand and reproduce the
  problem.

## Do you want to contribute code?

Thanks for your interest in contributing. Anybody is free to propose any changes
to this repository using Pull Requests. We appreciate every Pull Request, but
merging cannot be guaranteed. Before you submit your code, please check the
following prerequisites: 
 
* use git to manage your changes [*recommended*]
* please follow common code conventions
* add the required copyright header to each new file introduced, see [licensing
  information](LICENSE) [**required**]
* structure patches logically, in small steps [**required**]
    * one separable functionality/fix/refactoring = one patch
    * do not mix those three into a single patch (e.g. first refactor, then add
      a new functionality that builds onto the refactoring)
    * after each patch, the tree still has to build and work, i.e. do not add
      even temporary breakages inside a patch series (helps when tracking down
      bugs)
    * use `git rebase -i` to restructure a patch series
* test patches sufficiently (obvious, but...) [**required**]
* after creating a Pull Request: if you haven't signed the [Siemens Contributor
  License Agreement
  (CLA)](https://github.com/siemens/.github/blob/main/cla/cla.md) in the past,
  you'll be automatically asked as part of your PR to sign it online at the
  specified URL. After you've signed the CLA, your PR will automatically be
  cleared for merging if all other test stages succeed.

## Releasing the Industrial Edge app

Pushing a `vX.Y.Z` tag builds the Edgeshark Industrial Edge apps for `amd64`
and `arm64` and publishes them as a GitHub release, as
`edgeshark-X.Y.Z-amd64.app.zip` and `edgeshark-X.Y.Z-arm64.app.zip`. Tags with a
pre-release suffix, such as `vX.Y.Z-rc.1`, are published as pre-releases. App
versions follow this scheme:

* `X.Y` is at least the major.minor version of the ghostwire image in
  [`deployments/industrial-edge/app/edgeshark/docker-compose.yml`](deployments/industrial-edge/app/edgeshark/docker-compose.yml);
  the release workflow fails otherwise. `X.Y` usually follows ghostwire, but
  may run ahead of it for app deployment changes without a new ghostwire
  release.
* `Z` counts app revisions within `X.Y`: bump it for any change, such as a
  ghostwire patch release, a packetflix update, or deployment fixes. Reset it
  to 0 when `X.Y` changes.

The release notes consist of, in this order:

1. the notes for the upcoming release in
   [`deployments/industrial-edge/release-notes.md`](deployments/industrial-edge/release-notes.md),
   if not empty. Update this file before tagging each release, so that notes of
   a previous release don't carry over.
2. the annotation of the release tag, if any, for instance:

   ```bash
   git tag -a v2.7.2 -m "Show IE app icons and titles" \
       -m "Gostwire now gets a writable /tmp, needed for looking up IE app icons."
   git push origin v2.7.2
   ```

3. an automatically generated "OSS Images Versions" section listing the exact
   ghostwire and packetflix image versions.

The `arm64` app is derived on the fly from the same app template in
[`deployments/industrial-edge/app/`](deployments/industrial-edge/app/), as IE
requires each architecture to be a separate app: its `appId` and `title` are
overridden from
[`deployments/industrial-edge/app-arm64/detail.arm64.json`](deployments/industrial-edge/app-arm64/detail.arm64.json),
and its app repository directory is renamed from `edgeshark` to
`edgeshark-arm64`. Never change the `appId`s of already released apps.

### Reverse proxy route

The IE app doesn't publish packetflix's port 5001; it is only reachable via the
IED's reverse proxy at `/edgeshark/`, as configured in
[`nginx.json`](deployments/industrial-edge/app/edgeshark/nginx/nginx.json) with
`"isSecureRedirection": true`, so that an IED login is required. Browsers
opening the app from the IED UI are already logged in, and the [cshargextcap
Wireshark plugin](https://github.com/siemens/cshargextcap) logs in on its own
since v1.1.0. Keep in mind:

* `isSecureRedirection` only takes effect if the route's `headers` is valid
  JSON. However, valid JSON `headers` replace the IED's default proxy
  directives, so `headers` restates them, including `proxy_http_version 1.1`
  and the `Upgrade`/`Connection` headers that packetflix's capture WebSockets
  need.
* never set `isSecureRedirection` to `false`, as this exposes Edgeshark's
  capture service to anyone who can reach the IED.
* `X-Forwarded-Prefix` must be set to `/edgeshark`, as otherwise the UI's base
  URL (and thus its capture links) picks up the query string the IED UI appends
  when opening the app.

## Thank you!
