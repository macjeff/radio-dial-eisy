# Radio Dial for eisy

**Your local FM radio dial, on your eisy.** Enter your zip code and Radio Dial finds the FM stations near you. Choose a station from the menu, or step through them with Next and Previous like a real dial, and it plays through your eisy.

- **Choose your speaker:** pick which of the eisy's sound outputs plays from a menu on the node. With more than one speaker connected you can switch between them, and your choice is remembered.
- **Add your favorite pre-sets:** each one you add in the settings gets its own node with Play and Stop. Type call letters, frequency and place, or paste a stream address. Pre-sets are also added to the dial list.
- Volume on every node.
- Programs, scenes and buttons can start and stop the radio and see whether a station is playing or its stream failed. Nothing plays by itself.
- No account or key needed. You need a speaker connected to the eisy, for example through a USB audio adapter.

![The Local Stations dial node](radio_dial_local.png)

![The Radio Dial controller with Speaker](radio_dial_controller.png)

Stations come from the free, crowd-sourced Radio Browser directory, so not every station is listed and a stream can stop working. To find stations near you, your zip code is sent to a free zip code lookup service.

## Get it

In eisy-ui open Plugins, add a Store plugin, and pick **Radio Dial** (author macjeff). 7-day free trial, then $5.

FULLY COMPATIBLE WITH NEW EISY PLUGINS.

## Before you start

A speaker connected to the eisy, for example through a USB audio adapter.

## Settings (configuration page)

#### Your favorite pre-sets (one node each)
Each row below that is not a setting named `dial_zip`, `dial_miles` or `audio_device` is **one pre-set, and each pre-set gets its own node**.

To add a station:
1. Add a new row. The **name** is what the node will be called (for example `Orlando 106.7`).
2. The **value** is what to search for: call letters, frequency and place, in any order. Examples: `106.7 Orlando FL`, `WXXL 106.7 Orlando`.
3. Save. The node appears within a minute. (Or press Reload Stations on the controller.)

If you already have a stream address, put it in the value instead: `https://example.com/stream.mp3`. A stream address is always exact; a search is a best guess. To remove a pre-set, delete its row.

#### The Local Stations dial
**dial_zip**: your zip code, for example `32801`. The plugin finds the FM stations near that zip and saves the list, so it does not look them up every time. It looks again only when you change the zip or distance, or press **Find Stations**.
**dial_miles**: how far to look, in miles (default 60).

The **Local Stations** node has a **Tune** list (shown as `91.1 WASH-FM`, in frequency order), **Next Station** and **Previous Station** buttons that step through the list like a dial, **Stop**, **Find Stations** and the volume buttons. Your pre-sets above are added to this list too.

The list comes from the free, crowd-sourced Radio Browser directory (radio-browser.info), so it will not have every station, and a few may be listed in the wrong place. If a station is missing, add it as a row above and it joins the dial list.

#### Volume
Every node has a Volume value and Set Volume, Volume Up and Volume Down (steps of 10). They all control the same volume, which is the eisy's own volume for the audio device. If your speaker has its own volume knob or app, keep that where you like and use this one for fine changes.

#### Playing
Nothing plays by itself. A station plays only when you press Play (or Tune, Next, Previous) or a program sends it. Only one station plays at a time.

**audio_device**: only used until a speaker is picked on the node. `/dev/dsp1` is usually a USB audio adapter plugged into the eisy.

#### Speaker
Pick where the sound goes with **Speaker** / **Set Speaker** on the Radio Dial node. The list shows the eisy's own sound outputs and your choice is remembered.

## Changelog

### 1.0.0 - 2026-12
- First release.
- FM dial for your zip code: choose a station from a menu, or step with Next and Previous
- Choose the speaker from a menu of the eisy's sound outputs
- Add your favorite pre-sets, each with its own node
- Volume control
