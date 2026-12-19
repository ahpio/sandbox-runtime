# Keeping up with upstream

`@ahpio/sandbox-runtime` is a fork of [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime). It takes each upstream release and keeps its own changes on top. What the fork adds is in [.project/specs/the-fork.md](.project/specs/the-fork.md).

A pass merges one upstream release into the `ahpio` branch and releases it. Passes are made by hand for now. Each pass is logged here, newest first, so the next one starts from a known upstream tag.

## How a pass is made

1. Find the newest upstream tag: `git ls-remote --tags https://github.com/anthropics/sandbox-runtime | grep -v '\^{}' | sort -t/ -k3 -V | tail -1`.
2. Stop if it is the tag of the last pass.
3. Fetch it: `git fetch https://github.com/anthropics/sandbox-runtime tag <tag>`.
4. Make a branch `upstream/<tag>` from `origin/ahpio`, and run `git merge <tag>`.
5. In `package.json`, keep the name `@ahpio/sandbox-runtime` and the zod range, and set the version to `<upstream version>-rc.0`. Run `npm install --package-lock-only`.
6. In `NOTICE`, set the upstream version in its last line.
7. Read the upstream diff for new code that starts a proxy, filters a request or wraps a command. Each new path reads the gate, as the spec says.
8. Run `bun test`, with `test/sandbox/network-gate.test.ts` and `test/sandbox/mxc-config.test.ts`.
9. Open a pull request into `ahpio`. CI runs the integration tests and `release.yml` without the publish, on Linux, macOS and Windows.
10. Merge on Softov's word, and log the pass here.
11. Publish a GitHub release on the tag `ahpio-v<version>-rc.0`, marked as a prerelease, with `--target ahpio`. `release.yml` publishes it to npm under `next`.
12. Run ahpd's computer suite against the release candidate. Then set the version to `<version>`, and release the tag `ahpio-v<version>` the same way, under `latest`.

## Versions

- A release carries upstream's number: upstream `0.0.84` ships as `0.0.84-rc.0`, then `0.0.84`.
- A fork-only fix between two upstream releases ships as `<version>-ahpio.<n>`, such as `0.0.84-ahpio.1`. Its hyphen puts it under npm's `next`, and ahpd pins the exact version.
- A version with a hyphen goes to `next` and one without goes to `latest`, as `release.yml` decides from the tag.
- A fork release is tagged `ahpio-v<version>`. The fork holds upstream's tags, and a `v<version>` tag is upstream's commit. `release.yml` refuses any other tag, and a package that is not `@ahpio/sandbox-runtime`.

## Fork fix 1 - 2026-12-12, 0.0.83-ahpio.1

- `node-forge` goes from `^1.4.0` to `^1.4.4`, the fix of its low advisory, so an install that already holds 1.4.3 or older takes the fix. Upstream is still at `v0.0.83`, so this is a fork-only release, under `next`.
- ahpd pins `0.0.83-ahpio.1` exactly.

## Pass 2 - 2026-12-18, upstream v0.0.84

- Upstream `v0.0.84` at `2569a3f`, which is also upstream `main` on 2026-12-18.
- Merged in PR #4 as `acaade6`, on top of `0.0.83-ahpio.1` (PR #3). CI was green on all 25 checks.
- Conflicts: `package.json` and the lockfile kept the fork's name and took `0.0.84-rc.0`. `sandbox-config.ts` kept the fork's `network.enabled` beside upstream's new `network.default`.
- Gate review: upstream's request rules, `--parent-proxy` and the macOS default-allow profile all sit behind the proxy, which does not start with the gate off. On macOS the gate-off `(allow network*)` follows upstream's `(deny network* ...)`. This was read, not run on macOS.
- `0.0.84-rc.0` is on npm under `next`, published with provenance by `release.yml` run 50427992887 from the prerelease `ahpio-v0.0.84-rc.0` on `e25f285`. `latest` is still `0.0.83`. ahpd's computer suite passed against it (ahpd PR #765, green in CI). The stable `0.0.84` is on npm under `latest`, published with provenance by `release.yml` run 50446029388 from the release `ahpio-v0.0.84`. ahpd pins it.

## Pass 1 - 2026-11-22, upstream v0.0.83

- Upstream `v0.0.83` at `0bbebed0aa9a`, which is also upstream `main` on 2026-11-22.
- The fork's changes merged in PR #1 as `5ec7d8a`.
- `0.0.83-rc.0` is on npm under `next`, published with provenance by `release.yml` run 45039413969 from the prerelease `v0.0.83-rc.0` on `2a71a1f`.
- `latest` is `0.0.0`, a placeholder Softov published by hand so the trusted publisher could be set.
- The first stable release, on 2026-11-23, was made on the tag `v0.0.83`. That tag is upstream's, so `release.yml` run 45185942136 packed upstream's tree, and npm refused `@anthropic-ai/sandbox-runtime@0.0.83`. Nothing was published, and the GitHub release was deleted. Fork tags are `ahpio-v<version>` from then on.
