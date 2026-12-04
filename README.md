# Respeaker ESPHome integration (modified for Sonos)

This repository uses [formatBCE's reSpeaker ESPHome integration](https://github.com/formatBCE/Respeaker-ESPHome-integration) that holds ESPHome firmware that makes Home Assistant voice satellites from Seeed ReSpeaker boards and modifies it slightly for use with the Sonos 'announce' functionality.

Thanks to [formatBCE](https://github.com/formatBCE) for all his work on the [reSpeaker ESPHome integration](https://github.com/formatBCE/Respeaker-ESPHome-integration).

> ![CAUTION]
> Only `config/respeaker-xvf-satellite-example.yaml` has been modified to use this forked repository (because that's the only device I've been able to test with these changes). The others are unchanged from the [primary repo](https://github.com/formatBCE/Respeaker-ESPHome-integration).

## Modifications and reasoning

The following modifications were made for use with Sonos 'announce':

- A 'listen end' event was added in two places to designate to Home Assistant when the reSpeaker is finished listening. This is used to end the announcement, which reverts anything playing to its original volume
- All media output was changed from FLAC to MP3. Sonos' 'announce' functionality doesn't support FLAC

The following modifications were made for off-device functionality and preference:

- Two timer events were added, so that Home Assistant can mimic the timer functionality of the reSpeaker device
- The "Alexa" wake word was added

## Forked release process
This section has the steps to sync this repo with the primary, followed by the corresponding code.

1. Reset `main` to the latest included release (e.g. `2026.11.2`), both locally and on GitHub, and delete all tags (they will be pulled down again below)
2. Sync the fork with the primary repo via Github (https://docs.github.com/en/pull-requests/how-tos/work-with-forks/syncing-a-fork) and pull to local
3. Sync the tags with the primary repo (https://stackoverflow.com/a/70678097/5438550)
4. Rebase `main` onto `modifications-for-sonos` (with manual intervention for all merge issues)
5. In the forked repo only, merge `modifications-for-sonos` back to `main` (and don't delete the branch!)
    a. This must be done outside of GitHub, since this is separate from the primary repo (where a PR would be tracked)
6. Add a tag for the for the merge commit (something that relates to the primary repo's release, like `2026.11.3_sonos.0`)
7. Push main back to the forked repo
8. Update the corresponding configuration with the primary repo tag (e.g. `2026.11.3`) and the forked repo tag (e.g. `2026.11.3_sonos.0`)

Below is the code for the above steps, where applicable.

> [!NOTE]
> The formatting of the code below is for Powershell Core

    # Set the prior and new releases and the version of the forked code, for use below
    $prior_release = '2026.11.2'
    $new_release = '2026.11.3'
    $fork_version = '0'

    # 1. Reset main to the prior release and push it to remote, then delete all tags
    git reset --hard $prior_release
    git push origin -f
    # Delete remote tags, then local
    git tag -l | xargs -n 1 git push --delete origin
    git tag | xargs git tag -d

    # 2. Sync the forked repo (on GitHub), then pull to local
    git pull origin

    # 3. Sync tags (assuming `upstream` already exists and points to the primary repo)
    git fetch --tags upstream
    git push origin --tags

    # 4. Update `modifications-for-sonos`
    git switch modifications-for-sonos
    git rebase main

    # 5. Merge the changes back to main (creating a merge commit)
    git switch main
    git merge modifications-for-sonos --no-ff

    # 6. Add a tag for the Sonos-specific commit
    git tag -a "$($new_release)_sonos.$($fork_version)" -m "Added modifications tag for corresponding release."

    # 7. Push code and tags to the forked repo
    git push origin
    git push origin --tags

    # Continue with (8)

The remainder of the original README (as of version 2026.11.3) continues below.

## Devices

| Device | Hardware | Web installer |
| --- | --- | --- |
| [Respeaker Lite](readme/lite/README.md) | Seeed ReSpeaker Lite Voice Kit with the XIAO ESP32-S3 | [Install](https://formatbce.github.io/Respeaker-ESPHome-integration/lite/) |
| [Respeaker XVF3800](readme/xvf3800/README.md) | Seeed ReSpeaker XVF3800 USB 4-Mic Array with the XIAO ESP32-S3 | [Install](https://formatbce.github.io/Respeaker-ESPHome-integration/xvf3800/) |
| [Koala Satellite](readme/koala/README.md) | An ESP32-S3 board and the ReSpeaker Lite board in a 3D-printed casing | [Install](https://formatbce.github.io/Respeaker-ESPHome-integration/koala/) |

The web installer needs Chrome or Edge on a computer. The page of each device tells you how to build the firmware
yourself.

## Shared features

The voice satellite core gives these features to all devices:

- [Daily alarm and snooze](readme/alarms.md)
- [TTS URI event](readme/tts_uri.md)
- [Home Assistant blueprints](readme/blueprints.md)

## Releases

All devices use one release tag, for example `2026.11.0`. The [tags page](https://github.com/formatBCE/Respeaker-ESPHome-integration/tags)
shows all releases. The `respeaker_lite_ref` substitution in your configuration selects the release.

A release can have no changes for your device. Home Assistant then shows an update that changes nothing.

Each device can also use beta versions of the next release and the experimental Voice Incubator firmware. Read
[Firmware channels](readme/firmware-channel.md).

## Old repositories

The XVF3800 firmware and the Koala firmware had their own repositories before. Their old releases stay there, so a
configuration that uses them continues to build. But that configuration gets no new releases. To get new releases, use
the example configuration on the page of your device.

A device that you installed with the web installer moves to this repository with its next update. You do not need to
do a step.

## Licenses

The code in this repository uses the ESPHome license. Read [LICENSE.md](LICENSE.md).

The built-in sounds come from the Voice PE project. The sounds are © 2024 by Clayton Charles Tapp, under CC BY 4.0.
The `sounds/` directory holds copies in Ogg Opus format. Read [sounds/LICENSE.md](sounds/LICENSE.md) for the changes.
