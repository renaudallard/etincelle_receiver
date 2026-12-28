# Etincelle Receiver

A custom [Google Cast](https://developers.google.com/cast) **Web Receiver** (CAF) for the
[etincelle](https://github.com/renaudallard/etincelle) Android client and the
[Molotov TV Home Assistant integration](https://github.com/renaudallard/homeassistant_molotov_tv).

It plays Molotov / Fubo streams on a Chromecast, handles their Widevine (DRMtoday)
DRM, auto-selects the French audio track, and adds on-screen playback controls
driven by a TV remote. The integration, which calls it "Récepteur Arnor", casts to
nothing else. The app casts to it too, unless its experimental setting "Récepteur Fubo
officiel" is on.

## What it does

- **DRM** — reads `license_url` + `drm_token` from the cast `customData` and injects
  the `x-dt-auth-token` header on the Widevine license request (DRMtoday).
- **Credentials kept off the network** — a Chromecast gives its media status, with
  the `customData` of what plays, to any device of the local network that asks. The
  receiver moves the credentials (`access_token`, `drm_token`, `profile_id`,
  `user_id`) out of the request as it loads, and strips them from every status it
  sends, wherever the framework still holds a copy (the item being loaded, the
  queue items), so the status never carries them. The stream's own URL, which the
  status names, is not one of them, and neither is the answer to a request for the
  queue's items, which the framework does not let a receiver look at.
- **French audio** — auto-selects the French (VF) track when available.
- **Audio / subtitle tracks** — pick an audio track, or a subtitle track (or turn
  subtitles off), from the on-screen menu.
- **Remote controls** — an on-screen menu and direct D-pad seeking for devices with
  a remote (Chromecast with Google TV, Android TV).
- **Skip ads** — while playback is in an ad break whose end is known, a
  "Passer la pub : OK" pill is shown and **OK** jumps to the break's end. The
  receiver finds the breaks itself, with the rules of the etincelle apps: what a
  live stream marks (SCTE-35 in its manifest, or the shape of its periods: a
  jingle between two stretches of adverts, or, on a stream that shows that
  shape, one stretch of one to seven minutes between two longer ones), read
  from the manifest every half minute, and where the sender gives the channel's
  pictures as `tail_thumbnails_url` (TF1, TMC, TFX, TF1 Séries Films and LCI,
  whose own adverts, trailers and sponsors' cards follow those the stream
  marks), on past each mark to 24 s before the channel's logo comes back, read
  in the pictures about each mark's end only, where the programme is not back
  yet there, or to 24 s before the first caption typed live after the mark,
  when that comes sooner: a programme broadcast live, as the news, is captioned
  as it is spoken, each line growing out of the one before it, and can open
  without the logo (the captions about the same pictures are read from the
  manifest's caption track, and where they could not be, the tail is not
  offered; nor is it where, up to a minute after the mark, captions begin at a
  dialogue's pace, 27 lines a minute or more, and the logo scores 0.4 of its
  usual share or more in two pictures of five, as a film back at the mark
  under a faint logo); what it does not mark, from the logo that
  sits in a corner through the programme (the channel's, in an upper corner,
  before a show's own lower down, though a picture with the show's, when it
  stands out clearly, is the programme's too; where none stands out, the channel's found earlier or in
  the two hours before) and is gone during the adverts (such a guess ends half a
  minute before the logo is back, which channels put up again after the
  programme: the last adverts are left in), looked
  for in the pictures the service keeps of each channel (their address comes in
  the `customData` as `live_thumbnails_url`; without it only marked breaks are
  found); on the channels the sender flags with `separated_breaks` in the
  `customData` (those that put half a second of black between two adverts: M6,
  Gulli and a few others), from those blacks, which the size of the frames in
  the headers of the video segments gives away, read in three renditions (270,
  540 and 1080 lines), each with its own limits, or, where the browser refuses
  to read part of a segment as a Chromecast's does, from the whole segments of
  the 270 line one; where the sender also says `edge_joined` (M6, Gulli,
  Paris Première, AB 1, Automoto and Toute l'Histoire, live and in a
  recording), a black that falls across two segments counts too, which neither
  counts alone as the second opens on a key frame of the black's own; a header that gives its frames a length no video
  has, under 10 ms or over 100, makes no break; eight minutes behind the playhead where it comes (a load, a
  skip, a seek out of what the player read), then only about the blacks in the segments the player downloads itself,
  which CAF hands over (`played` in the status counts them): about a third of
  the 135 MB an hour that reading them all would take (a break runs from its second
  black to the one before its last, also across a card with a single black in a
  long break, and a logo guess that runs into it goes on to its end only once
  the pictures have placed it, as below, its blacks' own end being possibly in
  the programme; once
  such blacks are known, a logo guess is offered from the first of them, and the
  pill in a break by the blacks goes as far as the logo guess around it when
  that ends later; where the sender also flags it with `placed_breaks` (live,
  Paris Première, M6, Gulli, Canal J, TIJI, AB 1 and Automoto), such a break
  ends two pictures before the pictures show the
  programme back, as its blacks can run on into the programme and a programme
  can begin before its logo shows (a picture where the logo scores 0.4 of
  its usual share or more counts as the programme, as over a documentary's
  black and white opening, and a picture or two without the logo do not
  hold that return back when the logo shows just before them, or scores 0.4
  or more in the two before them, all within 16 s, as over an opening on a
  bright wall, nor three
  when the picture before them shows it as clearly as the programme does,
  as over an opening where it flickers), and only by the channel's own logo, as a
  show's own can come back after its programme; where the logo shows more than
  32 s in a row in it, the blacks joined two blocks of adverts around a piece
  of the programme and give no break, unless, on a live channel, those
  pictures are adverts with a brand in the logo's corner (the blacks about
  them, one at least within them, are then those of adverts, each a multiple
  of 5 s, 30 s at the most, plus the black itself, after the one before, or
  two such where a black between two adverts was not found, where a fade or a
  held picture of the programme falls anywhere, and the logo stays away for a
  minute or more after them, with two blacks or more), nor where the programme
  is back by the second black; one whose pictures keep the logo more than
  24 s after its second black is placed, on a live channel, only where its
  blacks, from the first to the one past those pictures, three slots or
  more, are each an advert's slot after the one before: adverts that begin
  the break with a
  brand in the logo's corner, not the programme still on;
  where the channel's own logo, seen just
  before, is away from 90 s to 20 minutes, over a picture or two with it or
  not read, around four blacks or more no more than three minutes apart, too
  few or too far apart for a break by them alone, that is a break too once
  the pictures place it, and only then, of the blacks from the last picture
  with the logo to 20 s after the last without it, as a programme's end
  credits on black can have some just before the adverts; and a logo guess
  runs on into such blacks only once they are placed);
  and in a
  recording (what the sender says is one, with `recording` in
  the `customData`), from its thumbnail strips the same way, or for an older
  one with none in its stream from the sheets of pictures the service keeps
  of it, which the sender gives as `sheets` (each picture timed from the start
  of its video, the manifest's presentationTimeOffset, and a guess from them
  beginning eight seconds after the first picture without the logo, and not
  before the captions stop, and ending as much sooner as they are further apart
  than four seconds), and from
  its captions (which can be back over the adverts of a channel that captions
  them, as the sender says with `captioned_adverts`: the break then ends with the
  logo, unless the pictures in between hold it faintly for a while), once it plays, and again five minutes later if the network cut
  that short, then from the blacks between its adverts, read only about the
  breaks those give (in the 270 and 540 line renditions, or the whole 270 line
  segments where part of one cannot be read): a break they give counts only
  within one of those, and ends at its last black but one, and one of those
  that runs into it goes on to its end only once the pictures place it, as
  live. Where the sender says the
  pictures place its breaks, with `placed_breaks` (on Paris Première, M6 and
  T18, where every edge so placed was checked by eye in 178 recordings), every
  strip is read, the blacks are read too where the logo is away two pictures
  in a row or more, and a break they give counts where the logo is away from a
  quarter of its pictures, the first within 24 s of its second black, and
  shows no longer than 32 s in a row within the break, which then
  runs from where the programme stops (the card before the adverts, when the
  channel's logo stands out clearly, else its second black) to where it comes
  back (the card after them, two pictures sooner when the logo is faint), even
  where the run of blacks took in some of the programme's, past pictures of it
  where the logo scores 0.4 of its usual share or more, as over a busy
  opening, and past a picture or two of it without the logo where the logo
  shows just before them, or scores 0.4 or more in the two before them, all
  within 16 s, or three where the picture before them shows it
  as clearly as the programme does, dark ones or ones of an opening where
  the logo flickers, then back over a still shot that touches that return
  (four to fifteen pictures in a row, 5 s apart at the most, without the logo
  but where its corner reads the same, within 0.02 from one to the next and
  0.1 or more for the first, three other pictures at the most between the last
  and the return, all read), as a presenter's introduction in a studio where
  the logo is drawn otherwise; one whose pictures have the programme back by its start
  does not count, within a guess or not. By a clear logo it begins no sooner
  than the first of the pictures with neither the channel's logo nor the show's
  up to its first black, as M6 takes the banner beside its logo off some 50 s
  before its adverts; at that black where neither was on in the 90 s before it,
  as M6 shows whole programmes without them, or where the channel's alone was on
  for longer than 32 s since both went, as over a film after a show with its
  own; at its second instead when no advert's length lies between the two, as
  the first can then be a fade; and once a logo that stays on after that black
  is gone. One that would be longer than twenty minutes ends at its last black
  but one. As a trailer, or an advert with a brand in that corner, often holds
  this beginning back, and as it is the second black by a faint logo or by a
  show's own, the skip is offered sooner: from where the logo goes, or later
  for as long as either logo shows on two pictures in a row within the next
  12 s, or is on for longer than 32 s, up to the first black, but not where
  that is more than six minutes before it, as a programme can show neither
  logo, or more than 90 s by a show's own, which can go well before the
  adverts, nor from before the end of another break, by its blacks or by a
  guess, nor where a logo then shows clearly for longer than 32 s before the
  break begins. Nothing is skipped unasked, and nothing is offered at
  the live point; the blacks are read up to a second before it, but never in
  the stream's newest 8 seconds. The status carries what the search is at as `customData.ad_skip`, with
  no address in it.
- **Live rewind hand-off** — when a live show is cast after rewinding into its
  time-shift window, the receiver reads `live_rewind_sec` from the `customData` and
  resumes that far behind the live edge instead of jumping to the live edge. A
  reload of its own later comes back as far behind as the stream was then being
  watched, not to that first rewind. A live stream found still playing at the
  start of its window ten seconds in, where it stands for a moment while loading,
  is taken to where the cast asked: its rewind, or the live point.
- **Continue watching** — with `playhead_url`, `playhead_payload` and `access_token`
  in the `customData`, the receiver posts the position to the Fubo playhead (an
  https address on fubo.tv or molotov.tv, any other is left unused) every
  10 s and marks the item watched when it plays to its end. Given `credits_sec`,
  where an episode's credits start, a position past it is posted as the full
  duration, so an episode left in its credits counts as watched.
- **Error notices** — surfaces playback errors briefly on screen instead of failing
  silently to a black screen.
- **Self-recovery** — recovers from a playback failure or a stall without
  intervention. On an error it first waits briefly for the phone to re-resolve
  fresh credentials and re-cast — the cached stream URL and DRM token are
  short-lived and cannot be refreshed on the device, so only the phone can mint
  new ones — and that fresh cast supersedes any reload. If no fresh cast arrives
  (e.g. the phone is away), it falls back to reloading the cached stream, backing
  off between attempts, and a reload resumes a replay where playback was. After
  repeated failures it stops and asks you to cast again rather than looping silently.
  An error the stream plays on through is left alone, and a stream that has not
  played yet gets 45 s before a stall counts, as its licence alone can take ten.
- **Deep buffering** — replays, recordings, and VOD buffer well ahead, so a brief
  network drop drains the buffer instead of stalling the show. Live is left small,
  since it cannot buffer past the live edge. Where a recording's subtitles end
  before its video, the player is told where, as it would otherwise wait for the
  missing ones after a jump or a resume past that point. A subtitle track that
  fails is dropped rather than stopping playback.

### Remote controls

| Key | Action |
|-----|--------|
| **◄ / ►** | Rewind 10 s / forward 30 s. **Hold to accelerate** — the step grows quickly the longer the button is held (capped high, so a held rewind crosses the 4 h time-shift window in a few seconds); the preview shows the target position and the speed (×N). Repeated presses accumulate and commit as a single seek. On demand, a seek (a sender's too) stops one second before the end, so that playing from there ends the programme instead of starting it over. On a live channel a rewind **stops at the start of the current programme** so you do not overshoot into the previous show; once stopped there, press **◄** again to rewind further back into the time-shift window. |
| **▼** | Open the menu (rewind, forward, restart, audio track, subtitles). |
| **▲ / Back** | Close the menu. |
| **OK** | Skip the ad break when the pill offers it; otherwise open the menu, or confirm the highlighted item. |
| **Play/Pause** | Pause or resume playback. On a live channel, pausing drops behind the live edge into the time-shift window. |

While you seek on a live channel, a thin bar at the bottom is scaled to the **current programme**: the
bar's left edge is where the show begins, the part of the show up to the seek target is filled in, the
live edge sits part-way along with the not-yet-aired remainder dimmer past it, a tick marks the live
edge, and any stretch too old to rewind to is drawn in a distinct colour. A rewind stops at the left
edge (the show start) unless you press **◄** again to go further back. The bar appears alongside the
seek preview and clears once you stop seeking, so it never sits on screen during normal playback.
The status carries the programme the bar is scaled to as `customData.programme` (start and end).

## Hosting

The receiver must be served over **HTTPS**, from any host. One option is **GitHub Pages**
on your own fork:

1. Fork this repository, then in the fork's **Settings → Pages** set the source to the
   `main` branch (root folder). It is then served at
   `https://<your-user>.github.io/etincelle_receiver/`.
2. That URL is your **Receiver Application URL**.

## Registering with Google Cast

1. Open the **Google Cast SDK Developer Console**: <https://cast.google.com/publish/>
   (a one-time $5 developer registration is required).
2. Create a **Custom Receiver** and set its URL to your hosted `index.html`.
3. Register your Chromecast as a **test device** to try it before publishing.
4. Copy the **Application ID** it issues.

Propagation of a new or updated receiver can take from 15 minutes to a few hours.

## Using it in the integration

Set your Application ID in the integration's `custom_components/molotov_tv/const.py`:

```python
CUSTOM_RECEIVER_APP_ID = "XXXXXXXX"  # your Cast Application ID
```

## Using it in etincelle (Android)

The [etincelle](https://github.com/renaudallard/etincelle) Android app casts to this receiver from
the phone by default; its Application ID is set in the app.

## Related

- etincelle Android client: <https://github.com/renaudallard/etincelle>
- Home Assistant integration: <https://github.com/renaudallard/homeassistant_molotov_tv>

## License

BSD 2-Clause — see [LICENSE](LICENSE).
