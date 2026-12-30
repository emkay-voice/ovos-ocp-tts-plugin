# <img src='https://raw.githubusercontent.com/emkay-voice/ovos-ocp-tts-plugin/main/icon.png' card_color='#26A69A' width='50' height='50' style='vertical-align:bottom'/> ovos-ocp-tts-plugin

An OCP stream extractor for text read aloud. A media entry whose uri is

```
tts//en-US/Once%20upon%20a%20time%2C%20there%20was%20a%20little%20mermaid.
```

plays as that sentence, spoken in the device's own voice.

It does not load a TTS engine of its own. It asks **ovos-audio** to render the sentence without playing it (the
remote rendering of OVOS-AUDIO-1 3.4: `speak:b64_audio`, which the bus also sends as `ovos.utterance.speak.b64` where it
can, answered by `ovos.audio.speech` or `speak:b64_audio.response`), writes the audio
to a cache file and hands the player that file. So the voice, its settings and ovos-audio's TTS cache are the ones the
device already uses, and there is never a second voice model in memory.

Made for [Emkay](https://github.com/emkay-voice/emkay), where reading fairy tales aloud should work like any other
media, and meant for OpenVoiceOS as a whole. The design is discussed in
[OpenVoiceOS/ovos-media#240](https://github.com/OpenVoiceOS/ovos-media/issues/240).

## How a reading plays

One uri is one sentence, or a short paragraph. A reading is a playlist of such entries, so the media player's own
controls do the rest:

- pause and resume, stop
- next and previous sentence ("go back a bit")
- the position is simply the playlist index, so a reading can be picked up where it stopped
- the now-playing screen shows the title, author and picture of the entries

Whoever has the text builds the playlist, for example the common reading pipeline, which keeps its own words for
"read me …", "continue reading" and so on, in every language it speaks:

```python
from ovos_utils.ocp import MediaEntry, PlaybackType, Playlist
from ovos_ocp_tts_plugin import reading_uris

reading = Playlist(title="The Little Mermaid", artist="H. C. Andersen", image=picture)
for uri in reading_uris(sentences, "en-US"):
    reading.add_entry(MediaEntry(uri=uri, title="The Little Mermaid",
                                 artist="H. C. Andersen", image=picture,
                                 playback=PlaybackType.AUDIO))
```

`reading_uris` ends each uri in the sentence's number (`tts//en-US/Who%20is%20there%3F#3`). Players find a track by its
uri, so without it a sentence that is said twice in a tale would send the player's position back to the first one. The
number is not spoken. For a single sentence there is `tts_uri(sentence, lang)`.

In the mediavocab terms ovos-media uses, a tale is a `BOOK` work; reading it aloud is how it is delivered, so it is a
release whose uri is `tts//…`.

## Install

```bash
pip install ovos-ocp-tts-plugin
```

It is picked up by every player that uses OVOS' stream extractors (`opm.ocp.extractor`), such as ovos-media. ovos-audio
must be running, as it always is on an OVOS device.

## Rendering ahead

The player asks for one sentence at a time, only when the one before it has ended, so each sentence would wait for
its own rendering. The extractor listens for the playlist (`ovos.common_play.play`) and, whenever a sentence is asked
for, renders the next few in the background, one at a time. When the player gets there, the sentence is ready, and
going back a sentence needs no new rendering either.

## Configuration

None needed, but there are two settings, below.

Rendered files are kept in `~/.cache/ovos-ocp-tts-plugin` for a day; ovos-audio's own TTS cache is what makes a
repeated sentence fast.

## Without the control panel

The settings are in `~/.config/mycroft/mycroft.conf`, under `media`:

| Setting | Default | What it does |
|---|---|---|
| `tts_prefetch` | `2` | Sentences rendered ahead of the one being played; `0` turns it off |
| `tts_render_timeout` | `60` | Seconds to wait for ovos-audio to render a sentence |

For example, on a slow device:

```json
{
  "media": {
    "tts_prefetch": 4
  }
}
```

If `mycroft.conf` already has a `media` part, put this inside it, next to the player's own settings.
Restart OpenVoiceOS afterwards.

## Development

```bash
pip install -e ".[test]"
pytest tests
```

## Questions and ideas

Ask, share an idea or show what you made in [Plugins & Voices](https://github.com/orgs/emkay-voice/discussions/categories/plugins-voices) in Emkay's discussions – reading needs no account. Something that doesn't work goes in this repo's [issues](https://github.com/emkay-voice/ovos-ocp-tts-plugin/issues).

## License

Apache-2.0. Made by [emkay-voice](https://github.com/emkay-voice), maintained by Andreas Lorensen.
