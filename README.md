# dsh-director

An unofficial Director plugin for DeepSeek Harness Web: shot planning, reference
binding, managed local ComfyUI submission, and the Assets and Production tabs.
One npm package; no separate Studio server.

## Install in Harness Web

1. Get the tarball dsh-director-<version>.tgz: download the release asset from
   [GitHub Releases](https://github.com/ai2764/dsh-director/releases), or build
   from source below.
2. In Harness Web open **Plugins - Add plugin** and paste the spec: that release
   URL, or the absolute path of the .tgz. Git repository URLs and npm registry
   names are accepted too.
3. Click **Install**, then **Enable now**. Restart Harness if prompted and
   refresh the browser.

## Install from the command line

```sh
dsh plugin --profile web add /path/to/dsh-director-0.2.171.tgz
```

Back up the profile package, patch and lockfile first; disable an older local
submit-plugin entry if it owns the same tool names. Restart Harness when no
active turn needs preserving, retaining its existing bind/trusted-host settings,
then refresh the browser.

## Self-install by a Harness session

A DeepSeek Harness session can install this plugin into itself. Steps 1-4 are
safe in-session; the restart in step 5 is not owned by the session:

1. Confirm or build the tarball: npm ci && npm pack in the source checkout, or
   download the release asset. Note its absolute path.
2. Back up the web profile package.json, cordis.patch.yml and lockfile.
3. dsh plugin --profile web add <absolute tgz path>.
4. Confirm the profile cordis.patch.yml carries the enabled dsh-director entry;
   the bundled patch adds it. Merge, do not overwrite the file.
5. Restart socket-safe outside the unit: stop deepseek-harness.socket and
   deepseek-harness.service, verify the node process is gone, start both again.
   A session that restarts its own unit dies mid-turn, so hand this step to the
   user or a scheduled systemd-run job.
6. Verify: http://127.0.0.1:3081 answers and /director-studio/api/health
   returns an ok:true JSON body. Report installed version, profile path and
   verification result to the user.

## Build from source

```sh
git clone https://github.com/ai2764/dsh-director.git
cd dsh-director
npm ci
npm pack
```

The pack ships compiled lib including the lib/book assets, bundled skills and
docs per its files allowlist.

## More

- Configuration, ports and connections: [docs/CONFIGURATION.md](docs/CONFIGURATION.md)
- Full feature, tool and development reference: [docs/REFERENCE.md](docs/REFERENCE.md)
- Release gates before public redistribution: [docs/RELEASE_REVIEW.md](docs/RELEASE_REVIEW.md)
- MIT license: [LICENSE](LICENSE), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
