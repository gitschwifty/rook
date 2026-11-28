# Rook on macOS

## Rook.app owns every permission

macOS gives each permission to the responsible process. launchd runs `Rook.app/Contents/MacOS/RookHelper --launch <python> desktop/rook.py ...`, and Python, the presence panel and every tool run as its children. So Microphone, Input Monitoring, Screen Recording, Accessibility and Automation all belong to `Rook.app` (`com.rook.helper`), and they survive Python and Rook updates. `launchd/install.sh` writes that plist.

Opening the installed `Rook.app` in Finder loads and starts its login agent if needed. If the agent is already loaded, Finder and System Settings' "Quit & Reopen" restart the same job through launchd.

`RookHelper --check-access` prints each grant without a prompt. `RookHelper --request-access microphone|input|screen|accessibility` shows Apple's prompt. Run them through `relay.py mac-access`, so the answer is Rook.app's.

## Rook in the menu bar

The Rook infinity icon in the menu bar opens **Restart**, **Open Config**, **Reload Config**, and **Quit**. **Open Config** opens this instance’s config directory in Finder. After editing `settings.json`, use **Reload Config** to apply live settings and see which changes require a restart. **Restart** restarts this instance’s launchd job. **Quit** stops Rook. Open Rook from Finder to start it again.

## Herdr with the Claude sandbox

Rook's Claude session allows its own local relay socket. To connect Rook to an existing Herdr instance, export `HERDR_SOCKET_PATH` with the absolute path of the running socket before generating the LaunchAgent with `launchd/install.sh`. Set `HERDR_CONFIG_PATH` to your Herdr config file to use its saved machines. Export `ROOK_ALLOW_HERDR_SOCKET=1` to let Rook's Claude session use the configured Herdr socket. This grants access to Herdr's control API, including writes. Reload the launch job after updating its plist.

## Obsidian dictation

Use **Open Config** to find the running instance’s config directory, then follow the [Obsidian plugin setup](../README.md#obsidian-dictation). If your previous LaunchAgent supplied the vault through environment variables, put the vault path in `obsidian.json` before regenerating the LaunchAgent.

## Speech performance and focus

Use `relay.py get tts_threads` to see the number of local synthesis threads used by Phonon, Pocket TTS, and the medium voice's fallback. The default is 2. Use `relay.py set tts_threads 1` to lower it to one thread at the next start. The setting accepts 1 to 16.

When `perf_logging` is on, `turns.jsonl` records the frontmost app, presence window state and keyboard event tap status at playback start and end, plus focus changes during playback. It also records notifications when Quartz disables the event tap. Speech and request IDs are included when available. Window titles and keystrokes are omitted.

## Helper build and dev signing

Run `macos/RookHelper/build.sh` to compile and sign `~/Applications/Rook.app`. On first run, it creates a dedicated keychain at `~/Library/Keychains/rook-dev.keychain-db` (password stored with mode `0600` at `~/.config/rook/dev-keychain.pass`) and a self-signed `"Rook Dev"` code-signing certificate, without touching `login.keychain-db` or trust settings. Because the designated requirement binds to `com.rook.helper` and the certificate rather than a binary code hash, macOS keeps each grant across rebuilds.

Both signing paths use hardened runtime with `Rook.entitlements` (microphone and Apple Events). Without them, those calls fail silently.

## Public release signing

A public release needs an Apple Developer ID Application certificate (passed via `ROOK_SIGN_IDENTITY`) instead of the local self-signed dev certificate.
It also needs Apple notarisation (`xcrun notarytool` plus `xcrun stapler`) so Gatekeeper accepts the helper on other Macs without manual overrides.
