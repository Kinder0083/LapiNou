<!-- SPDX-License-Identifier: MIT -->
# Changelog

## Unreleased

### Fixed

- A computer that had forgotten the rabbit finds it again. The rabbit's Wi-Fi loses about one broadcast in eight (group frames that fail CCMP's check, by bursts), and now and then the ARP question that asks for the rabbit's address was among them. The rabbit now announces its own address every 20 s (`/usr/scripts/arp_announce`, an unsolicited ARP, under immortaldog), so the network's computers keep it and check it by unicast, which always gets through.

- A tag's speech that fails no longer passes for done. The tag listener used to log `tts done` as soon as the text was taken, and a speech server that couldn't be reached gave silence. It now waits for the speech to be played and logs `tts played` or `tts failed`; when it failed, the nose pulses red while the error sound plays. The web API's `tts` still answers at once.
- A speech server that doesn't answer is given up after 3 s instead of 10 s, so the rabbit stops counting as speaking sooner.
- The clock is set again when the first try at boot fails. The start-up tried the time servers once, for 30 s, and a rabbit that got no answer kept a 1970 clock, so every HTTPS request failed, until the next boot. ntpd now runs all the time: it tries again until a time server answers, and keeps the clock right. The start-up logs whether the clock was set.
- immortaldog no longer stops restarting a program after the clock is set back. It measured the 5 s between two starts on the wall clock, so a clock set back by a year made it wait for a year; it now uses the monotonic clock.
- `/dev/null`, `/dev/zero`, `/dev/random`, `/dev/urandom`, `/dev/full`, `/dev/ptmx` and `/dev/tty` are usable by every user again. linuxrc made them mode 0666, but mdev's second scan gave them its default, 0660 root.

### Changed

- The web server, its programs and the tag listener run as the user `web`, not as root. A fault in them no longer gives root on the rabbit. Only `reboot` keeps root for them, through BusyBox's setuid rules in `/etc/busybox.conf`. `setclock` now waits (28 s at most) for the clock that ntpd keeps set, with the same answer. The SSH page reads the keys' public parts that `sshd.sh` writes, and `sshd.sh` makes missing host keys before Dropbear starts. immortaldog passes the arguments after the program on to it.
- At boot the start-up stops its own LED tool as soon as led-daemon is on the bus, and led-daemon goes on pulsing the nose cyan until the clock is set and the rabbit is ready.
- A snapshot copies the camera's picture and leaves `/tmp/picture.jpg` in place: `/tmp` stays root's.

### Added

- LapiNou's page has a Badges view (`#badges`): it learns RFID tags with the rabbit's countdown, lists them, and gives a tag its name, colour and action (any of the 14 the old page offers, a Home Assistant webhook included), tests a URL request, removes an action, and forgets a tag or all of them. It is in French and runs the same programs as the RFID tags card of the old page ("Avancé"), which stays as it was.
- The sound surveillance recognises what it heard: each recording goes through CED mini (AudioSet's 527 sounds, through sherpa-onnx, about 0.02 s for 10 s of sound on the server's CPU), and the event says the sounds found (`sons`: dog, speech, broken glass, alarm…) and the gravest of them (`alerte`: an explosion or gunshot, broken glass, an alarm, screams, crying, knocks or a door, a dog). `models fetch` downloads the model (SHA-256 checked); without it the events have no sounds. Settings `[surveillance] classify` and `classify_min_prob`.
- Sound surveillance: while it is armed from Home Assistant (a switch per rabbit), the LapiNou server watches the rabbit's microphone, which it already receives. Home Assistant gets the sound level, "noise detected" (above an adjustable threshold for 300 ms), "voice detected" (Silero VAD) and an event at the end of each 10 s recording (3 s before the sound included), with the WAV's address and, when a voice was heard, what was said. What the rabbit plays itself never triggers it, nothing is examined or kept while it is off, and the armed state survives a server restart. It needs `[mqtt] host` on the server; settings in `[surveillance]` (docs/lapinou/mqtt.md).
- Home Assistant gets the web page's other functions through lapinou-mqtt: selects for the USB stick's radios, moods and stories, and buttons for a random mood, pause, resume, stop, next, previous, saying the time, random ears, going to sleep, waking up and waking up silently. They run the web page's own programs, so they follow its rules. The lists are read again every 5 minutes, and a select whose list is empty is taken away.
- The test speech-recognition server can recognise what is said (`asr_server.py --answer recognise`, `app_server.py --asr-answer recognise`): Parakeet TDT 0.6B v3 on the CPU, through sherpa-onnx (a new package of `tools/app-server`), in 25 European languages, with Silero VAD to find the end of the speech. It answers the grammar's alternative closest to what was said, or that nothing matched, or that nobody spoke. On the rabbit, a long press and "hello" starts the Hello application. `asr_server.py --fetch` gets the model files (about 640 MB).
- The rabbit's recognition audio is now documented as it is: mu-law at 8000 samples a second (voice-daemon reads 16 kHz and sends every second byte), not 16 kHz.

## v0.2.0 (2026-10-28)

### Fixed

- A tag whose action is an `https://` URL now works. The tag listener's curl checks certificates, but the system had no CA certificates, so every such request failed.
- A tag laid on the nose gets the same feedback whether or not the app server is reachable, and only once. Before, the light, sound and ear move came from the controller, which reacts only once logged in to its app server: without it, a tag with an action got only a short green flash before its action, and an unknown tag got nothing at all; with it, a tag from the web page got the controller's reaction and the tag listener's flash at the same time.
- Stopping a sound no longer logs the warning "player not exited properly: bug". The multimedia daemon stops the player by ending it, and it took that end for a fault.
- Learning a new tag from the web page no longer makes the rabbit say it doesn't recognise the object.
- The voice daemon answers other requests while it connects to a speech recognition server. It used to wait for the connection inside the call that started recognition, so a server that didn't answer held up speech and every other call for up to 5 s per server. Stopping recognition during the connection now ends the session.

### Added

- The tag listener gives every tag's feedback, in the rabbit's language. The nose turns red as soon as a tag is read (about 0.2 to 0.4 s after it on a rabbit; a speech action then starts about 2.5 to 3 s after the tag). A tag with an action, or an application's tag, then plays a tone before its action or application. A tag learned on the web page but without an action plays the error sound and "I know this object, but it hasn't been given an action yet". An unknown tag plays the error sound and "I don't recognise this object". Nothing shows or plays while the rabbit sleeps or an application has control. The new phrase is in English, French, German and Spanish; other languages use the English one.
- The device test application also takes a photo directly and streams video for 5 s, then stops it. The device test procedure in `docs/app-server.md` ends by removing the application from the rabbit.

### Changed

- The controller no longer reacts to a tag itself: no orange and green pulses, no `notify.mp3`, no "tag unknown" sound and no ear move. It still passes the tag to an interactive application and to the app server. The tag listener starts an application's tag through two new controller methods, `has_tag_app` and `start_tag_app`.
- One error sound for the whole system: the install's error sound is now `error.mp3`, on the stick and in `/usr/karotz/sounds`.
- The notification tone and the camera's shutter are WAV files: `notify.wav` (a tag about to run its action or application, a tag learned, the app server gone) and `shutter.wav`. The player is done with a WAV about half a second sooner than with an MP3, so what follows the sound comes sooner. `notify.mp3` and `shutter.mp3` are gone: an application that plays `notify.mp3` by its path should play `notify.wav`.
- Applications' HTTPS requests (`http` in karotzVM, and the `social` posts) now check the server's certificate against the CA certificates in `/etc/ssl/certs`, from the ca-certificates package. A request to a server whose certificate is self-signed, expired or for another name gets `"curl error"`, and the log says why. The check adds about 0.2 s of CPU per request on the rabbit; a whole request to a site such as example.com or github.com takes 0.7 to 2.6 s. An HTTPS request made before `ntpd` has set the clock after a boot waits for it, for up to 60 s. The checks can't be turned off.

## v0.1.1 (2026-10-26)

### Fixed

- The web page and the API no longer wait for the controller. The controller answers no one while it waits for its app server (up to 5 s at a time), so every status request and every action on the rabbit could stall for seconds. The tag listener now follows the controller's state from its signals and keeps it in RAM; a request asks the controller itself only when that state isn't known yet, and waits 1 s at most.
- `libpython2.4.so.1.0` is now stripped like the rest of the system. Python installed it read-only, so Buildroot's strip step skipped it silently.

### Changed

- A faster web page. On a rabbit, for a request from a computer on the network: `status` 1.09 s → 0.70 s, `lapinlibre/status` 0.94 s → 0.53 s, `voice_list` 0.45 s → 0.22 s. Taking a picture reaches the camera in 0.19 s instead of 0.58 s, so the shutter sounds about half a second after the click.
- LapinLibre's own programs are stripped in the image, and their code holds no build paths. The rabbit's `/usr` uses 45.5 MB instead of 58.4 MB, and `usr.tar.gz` is 16.6 MB instead of 21.2 MB.

### Added

- The camera gallery has a bin button on each picture, which deletes that picture and its thumbnail after a confirmation. The new endpoint is `lapinlibre/snapshot_delete?filename=`.

### Known issues

- When a new tag is learned from the web page, the rabbit still says it doesn't recognise the object the first time the tag is laid. The controller checks only the web API's tag store, which doesn't have the new tag yet.

## v0.1.0 (2026-10-25)

The first release.

- The whole system built from source: a GCC 14.3 and uClibc-ng toolchain, Buildroot for the libraries and tools, Linux 2.6.32 for the rabbit's board, V8 for applications, and the rabbit's own programs (the controller, the daemons, karotzVM) in C and C++.
- A USB key that installs the system on the rabbit, with the settings in `lapinlibre.txt` (Wi-Fi, a fixed address or DHCP, the name on the network, the web password, the SSH key, the language, the app server).
- A web page on the rabbit: status, LED, ears, sounds, speech, the camera and its gallery, RFID tags with actions, the USB stick, logs, SSH keys and restart.
- An HTTP API compatible with OpenKarotz's, so existing scripts and home-automation plugins can drive the rabbit, plus LapinLibre's own endpoints.
- An app server and a speech server to run on your own computer, for the rabbit's applications, speech and speech recognition.
- SSH with the key from `lapinlibre.txt`.
- Tests: behaviour scenarios and aggressive tests under qemu, the image tests, the app server tests, and tests for a real rabbit.
