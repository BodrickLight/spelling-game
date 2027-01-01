# How good are browser UK English voices?

Research for [issue 4](https://github.com/bodricklight/spelling-game/issues/4), January 2027.

## Short answer

- **Yes at no cost, but not reliably with live browser voices alone.** What the player hears depends on the browser, installed Windows voices and the internet connection.
- **Edge on Windows is the best live option.** It offers several natural UK voices, all online-only. Chrome has two online UK voices. Firefox has only what the operating system supplies.
- **Every live setup can lack a UK voice**, so the game must check by language and never fall back silently to an American one.
- **Recommended mix:** ready-made audio files for Built-in Words, a live voice for Added Words, and a home recording that overrides either. Any bad word can then be replaced.
- **Best free generators to compare:** Piper (`alba`, `cori`, `vctk`) and Kokoro (`bf_emma`). Avoid Piper's `alan` and `semaine` voices on licence grounds.
- **Sound quality is not judged here.** That is for the real-PC test.

*Evidence:* claims marked † rest on search extracts because the page itself could not be opened. Confirm them before relying on them.

## Live browser voices

### What comes with each browser on Windows

| Browser | UK voices | Internet? |
| --- | --- | --- |
| Edge | Sonia, Libby, Maisie (a child's voice), Ryan, Thomas: "Microsoft … Online (Natural)" ([Readium list][readium-en]) | Needed ([Readium notes][readium-notes]) |
| Chrome | "Google UK English Female" and "Male", both marked `remote` ([Chromium source][chrome-manifest]) | Needed |
| Firefox | None of its own ([Readium notes][readium-notes]) | No, for Windows voices |
| Any, if installed in Windows | Hazel, Susan, George ([Readium list][readium-en], [Microsoft][ms-voices]†) | No |

- Installed Windows voices depend on the system's locale and language packs ([Mozilla bug 2043745][moz-fp]†). A PC set up in US English may have no UK voice.
- Chrome reads Windows' newer "OneCore" voices and uses the older set only if that fails ([Chromium source][chrome-win]). Firefox registers both ([Firefox source][ff-sapi]).
- Windows 11's downloadable natural voices work offline, but Readium reports they are not properly listed in Chrome or Firefox ([Readium notes][readium-notes]). Do not plan on them.

Readium's list is a community project, not a vendor promise.

**macOS:** Daniel is preloaded, along with basic versions of Arthur and Martha; others can be downloaded ([Readium list][readium-en]). Safari does not list downloaded voices ([Readium notes][readium-notes]).

**Linux:** Chrome-branded builds include the Google voices ([source][chrome-loader]), but system voices need the `--enable-speech-dispatcher` switch ([source][chrome-linux]).

### Known bugs and limits

- **Voices load late.** The list may be empty at first, and `voiceschanged` fires when it changes ([specification][spec]).
- **A click is needed first.** Chrome reports `not-allowed` if speech starts before the player interacts with the page ([source][blink], [Chrome 71 notes][chrome71]†). A "Start" button solves this.
- **Long speech stops.** Chrome's Google voices can fail after about 14 seconds ([Readium notes][readium-notes]). Words and short sentences are well under this.
- **Edge can break.** Users of Edge 150 reported "undefined" voice names and speech in the default American voice. One said an update fixed it ([Microsoft forum][edge150]†).
- **Short clips may be cut off on Bluetooth.** One Firefox report describes this, but was closed as not reproducible ([Mozilla bug 1941397][moz-bt]†). Test it; leading silence in files, or a lead-in such as "Your word is…", may help.
- **Pronunciation markup will not help.** Chrome strips SSML tags for Windows voices ([source][chrome-win]), and the specification lets any engine ignore them ([specification][spec]).
- **Words leave the PC.** Chrome's Google voices send the text to Google ([source][chrome-ext]). Keep personal details out of example sentences.

### Detecting that no suitable voice is present

1. Call `getVoices()`, listen for `voiceschanged`, and wait briefly (say two seconds) before giving up.
2. Keep voices whose `lang` is `en-GB`, ignoring case. Reject names containing "undefined".
3. Rank them by a preferred-name list, then any other `en-GB` voice. Let the grown-up choose and save one.
4. Set both `voice` and `lang`. With no voice set, the browser chooses its own default ([specification][spec]).
5. `localService: false` marks an online voice ([specification][spec]). Being listed does not prove it works, so treat an `error` event, or no `start` within a few seconds, as failure.
6. On failure, use a file or recording. If none exists, offer a different Spelling Activity. Do not mark the word wrong.

Software cannot detect a *bad* or American-sounding voice. Add a "Test the voice" button for the grown-up.

## Audio files generated ahead of time

A build session generates each clip once and the site serves ordinary audio files. They sound the same in every browser and can be checked by ear.

Rough size (own estimate): 1,000 words, each with a two-second word clip and five-second sentence at 32 kbit/s, is about 28 MB, loaded a clip at a time.

### Piper

The engine is GPL-3.0-or-later. The project grants no licence for the voices: rights depend on each voice's recordings and on any voice it was fine-tuned from ([Piper licensing][piper-lic]). Whether a model legally derives from its recordings is unsettled.

| UK voice | Recordings' licence | View |
| --- | --- | --- |
| `cori-high` | Public domain; trained from scratch ([card][cori-high]) | Cleanest licence |
| `cori-medium` | CC BY 4.0 ([card][cori-med]) | Good; credit needed |
| `alba-medium` | CC BY 4.0, base also CC BY 4.0 ([card][alba]) | Good; credit both |
| `vctk-medium` (109 speakers), `aru-medium` (12) | CC BY 4.0 ([Piper list][piper-comm]) | Good; choose a speaker by ear |
| `southern_english_female-medium`, `northern_english_male-medium` | CC BY-SA 4.0 ([Piper list][piper-comm]) | Share-alike reach is unclear |
| `jenny_dioco-medium` | Custom; generated clips may be distributed ([dataset][jenny]) | Speaker is Irish, despite the `en_GB` label |
| `alan-medium` | All rights reserved ([card][alan]) | Avoid |
| `semaine-medium` | CC BY-NC-SA 4.0 ([card][semaine]) | Avoid: non-commercial and share-alike |

- **Download fresh copies and check each `MODEL_CARD`.** Several voices were retrained in late 2026 under the same names; older copies descend from restricted recordings ([Piper][piper-comm]).
- **Single words are a risk.** A sample-generator fork's notes say audiobook-trained models tend to perform poorly on single words and short phrases ([notes][psg]). The Cori voices are audiobook-trained. Generating a sentence and cutting out the word is a possible remedy.

### Kokoro

- The code and weights are Apache-licensed ([project][kokoro]). The model card says an early version was trained only on permissive or non-copyrighted audio ([model card][kokoro-card]†); the current version also credits synthetic data ([project][kokoro]). Individual voices have no detailed licence trail that I could find.
- It has eight UK voices. Its author's grades put `bf_emma` top at B-, then `bf_isabella`, `bm_fable` and `bm_george` at C ([voice table][kokoro-js]).

### Generators to avoid

Do not capture Edge or Google voices into files: I found no licence permitting it.

## Neural voices running in the browser

- **Kokoro** has a browser library ([kokoro-js][kokoro-js]). Its compressed model is about 92 MB ([model files][kokoro-onnx]†).
- **Piper** has browser ports such as [piper-tts-web][ptw], which stores the model after first use. UK voice models are 63-114 MB ([voice index][piper-index]). GitHub blocks files over 100 MiB ([GitHub][gh-size]), so `cori-high` could not be committed normally.
- Both rely on eSpeak NG for pronunciation, which is GPL-3.0-or-later ([eSpeak NG][espeak]). Kokoro's browser dependency is labelled Apache but [uses eSpeak NG][phonemizer]; treat shipping it as having GPL duties.

This would voice Added Words offline, but with a large download and unknown delay. Leave it unless live voices disappoint.

## Recorded-word collections

- **Wikimedia Commons / Lingua Libre:** many recordings. UK files often follow `en-uk-word` naming ([Wiktionary][wikt-audio]†). Licences, speakers and quality vary by file, and Lingua Libre content is CC BY-SA 4.0 ([Lingua Libre][lingua]†).
- I found no complete, single-speaker UK set of everyday words. UK coverage of our list is unverified.

Use these only to patch odd words.

## Home recordings

The browser can [record a microphone][mediarecorder] on an HTTPS page, after permission ([MDN][gum]).

- **Privacy:** a voice is a personal detail. Keep recordings in the game's browser storage and its backup, never in this public repo or site.
- **Effort:** best for Added Words and fixes, not hundreds of Built-in Words.

## Homophones and badly spoken words

- **Homophones** ("there/their/they're") sound identical, so better voices cannot help. Always play word, sentence, word, and show the sentence with a gap. Require an example sentence for any word flagged as a homophone.
- **Same spelling, two sounds** ("read", "lead", "wind"): eSpeak NG chooses using grammatical hints ([dictionary][espeak-list]), which a lone word lacks. Generate from a sentence, or give Piper exact sounds using `[[ … ]]` ([Piper][piper-cli]).
- **Live voice says it badly:** let each word have a hidden "say it as" respelling, sent to the voice but never displayed. Otherwise use a recording.

## Options compared

| Option | Reliable? | Works for Added Words? | Main drawback |
| --- | --- | --- | --- |
| Edge live voice | Medium | Yes, instantly | Online; tied to Edge |
| Chrome live voice | Medium | Yes, instantly | Online; two voices |
| Windows installed voice | Medium-high once installed | Yes, instantly | May be absent; older voices |
| Ready-made files | High | No, needs a build session | Every clip needs checking |
| In-browser neural | Unknown | Yes | Large download; speed untested |
| Word collections | Medium | Sometimes | Patchy; mixed licences |
| Home recordings | High | Yes | Grown-up's time |

**Suggested playing order:** home recording, ready-made file, live `en-GB` voice, then a Spelling Activity that needs no sound.

## What to try on the real PC

Use the headphones or speakers the player normally uses.

1. Note the operating system, browser and version. List every `en-GB` voice with its `localService` value, in Edge and Chrome.
2. Play "because", "there", "said", "Wednesday", "thought" and "through" alone, then in a sentence. Can the word be identified without seeing it?
3. Compare Edge Sonia, Ryan and Libby, both Google UK voices, and any installed Windows voice.
4. Blind-compare files from Piper `cori-high`, `alba` and `vctk`, and Kokoro `bf_emma` and `bm_george`.
5. Listen for clipped starts on the first word and after a minute's silence.
6. Disconnect the internet and replay. Does the fallback start promptly?
7. Make one home recording and check its volume against the files.

Pass mark to agree first: for example, at least 19 of 20 words identified on first hearing, and a voice the player does not mind hearing daily.

[readium-en]: https://github.com/readium/speech/blob/main/json/en.json
[readium-notes]: https://github.com/readium/speech/blob/main/docs/WebSpeech.md
[chrome-manifest]: https://github.com/chromium/chromium/blob/main/chrome/browser/resources/network_speech_synthesis/mv3/manifest.json
[chrome-ext]: https://github.com/chromium/chromium/blob/main/chrome/browser/resources/network_speech_synthesis/mv3/tts_extension.js
[chrome-win]: https://github.com/chromium/chromium/blob/main/content/browser/speech/tts_win.cc
[chrome-linux]: https://github.com/chromium/chromium/blob/main/content/browser/speech/tts_linux.cc
[chrome-loader]: https://github.com/chromium/chromium/blob/main/chrome/browser/extensions/component_loader.cc
[blink]: https://github.com/chromium/chromium/blob/main/third_party/blink/renderer/modules/speech/speech_synthesis.cc
[chrome71]: https://developer.chrome.com/blog/chrome-71-deps-rems/
[ff-sapi]: https://github.com/mozilla-firefox/firefox/blob/main/dom/media/webspeech/synth/windows/SapiService.cpp
[moz-fp]: https://bugzilla.mozilla.org/show_bug.cgi?id=2043745
[moz-bt]: https://bugzilla.mozilla.org/show_bug.cgi?id=1941397
[ms-voices]: https://support.microsoft.com/en-us/Accessibility/windows/narrator/appendix-a-supported-languages-and-voices
[edge150]: https://techcommunity.microsoft.com/discussions/edgeinsiderdiscussions/edge-version-150-javascript-speechsynthesis-getvoices-undefined-voices/4538591
[spec]: https://github.com/WebAudio/web-speech-api/blob/main/index.bs
[piper-lic]: https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/LICENSING.md
[piper-comm]: https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md
[piper-cli]: https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/CLI.md
[piper-index]: https://github.com/rhasspy/piper-samples/blob/master/voices.json
[cori-high]: https://github.com/rhasspy/piper-samples/blob/master/samples/en/en_GB/cori/high/MODEL_CARD
[cori-med]: https://github.com/rhasspy/piper-samples/blob/master/samples/en/en_GB/cori/medium/MODEL_CARD
[alba]: https://github.com/rhasspy/piper-samples/blob/master/samples/en/en_GB/alba/medium/MODEL_CARD
[alan]: https://github.com/rhasspy/piper-samples/blob/master/samples/en/en_GB/alan/medium/MODEL_CARD
[semaine]: https://github.com/rhasspy/piper-samples/blob/master/samples/en/en_GB/semaine/medium/MODEL_CARD
[jenny]: https://github.com/dioco-group/jenny-tts-dataset
[psg]: https://github.com/fherreror/piper-sample-generator/blob/master/README.md
[kokoro]: https://github.com/hexgrad/kokoro
[kokoro-js]: https://github.com/hexgrad/kokoro/tree/main/kokoro.js
[kokoro-card]: https://huggingface.co/hexgrad/Kokoro-82M
[kokoro-onnx]: https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX
[phonemizer]: https://github.com/xenova/phonemizer.js
[ptw]: https://github.com/Mintplex-Labs/piper-tts-web
[espeak]: https://github.com/espeak-ng/espeak-ng
[espeak-list]: https://github.com/espeak-ng/espeak-ng/blob/master/dictsource/en_list
[gh-size]: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github
[wikt-audio]: https://en.wiktionary.org/wiki/Wiktionary:Audio
[lingua]: https://meta.wikimedia.org/wiki/Lingua_Libre
[mediarecorder]: https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder
[gum]: https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia
