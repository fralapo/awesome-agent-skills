# Chapter 4: Delivery, Formats, Safe Areas, Captions and Loudness

## Purpose
What leaves the editor must survive the destination: the right shape, readable text, a consistent level, a file that platforms will not damage, and a version that works muted. Evidence labels: primary-source, platform-statement, vendor-benchmark, practitioner, general. Platform dimensions, interface zones and limits change; every figure below is orientation, to be re-checked. Encoding commands belong to `ffmpeg`.

## 4.1 Compose for each format, not crop
- **Principle**: Cropping a 16:9 master is not enough for vertical or square: compose each format, or keep the key content inside a central safe area. (general)
- **How it works**: Interface overlays cover the top and bottom bands and part of the side edge of a vertical frame, so faces and titles belong in the centre. Platforms state that vertical video should fill the full screen, carry no watermark and avoid blurry footage. (platform-statement)
- **Moves**: Set the vertical or square format on the timeline before export instead of letting a platform or a delivery step crop a horizontal picture; one edit can produce several versions this way. Preview other aspect ratios with a safe-area overlay rather than changing the project format; keep the master at the project resolution. Check each version at its real size on a phone, with the in-app preview where one exists.
- **Evidence**: general and platform-statement. Sources disagree on the exact size of the covered areas and no official figures were found in the material used; verify on the device. A central safe area is the cautious choice.
- **Trade-off**: Dedicated versions cost an edit pass each.
- **Does not hold when**: a single placement is ever used.

## 4.2 Captions and subtitles are a layer, with their own checks
- **Principle**: Many viewers watch without sound, so the message must work with subtitles, and the topic must be clear from the first frame. Titles, logos and subtitles are added in post. (general; platform-statement for the muted viewing)
- **Moves**: Add accurate subtitles that carry the message alone. Automatically generated captions are a draft: review every line for names, numbers and brands. Keep one or two lines on screen, use a strong outline or background on busy scenes, keep text away from the platform's own buttons, and use one consistent style. Use large, high-contrast text and check it with a safe-area overlay; for repeated titles such as lower thirds, build one, adjust it once, duplicate and change only the text. Write alternative text for images and put the call to action in the caption too, which also helps people using assistive tools.
- **Evidence**: practitioner and general. A vendor claim of a retention uplift from subtitles is not verified and is not used here.
- **Trade-off**: A burned-in caption cannot be switched off or translated; a sidecar track can, but not every platform shows it.
- **Does not hold when**: the video is purely musical or abstract with no spoken content.
- **Risk**: Stacking your own captions on top of platform captions makes the text overlap. Safe alternative: one caption layer per video.

## 4.3 Audio rights
- **Principle**: Prefer original or licensed audio; check which sounds your account type can use. (practitioner)
- **Moves**: Use original or licensed sound; verify account-level audio rules before publishing; keep a note of the licence of every track.
- **Evidence**: practitioner. Account-level rules are platform-specific.
- **Trade-off**: Trending audio can lift reach but is the riskiest for rights.
- **Does not hold when**: you own the recording and its composition.
- **Risk**: Unlicensed audio can be removed or muted, which takes the sound element away from the video. Safe alternative: original or licensed sound. This area is regulated (copyright and licensing, Italy/EU, snapshot 2026-12-04); verify the current text and the platform terms before publishing.

## 4.4 Loudness: measure it, aim at the destination
- **Principle**: Loudness in LUFS measures average perceived level over time; true peak (dBTP) measures the highest reconstructed sample; plain peak readings (dBFS) are neither. Do not treat them as equivalent. (general)
- **Moves**: Set the integrated loudness to the specification of the destination and keep the true peak under the ceiling that specification sets; check by ear. Orientation only: a broadcast loudness recommendation (EBU R 128, 2023 revision) sets programme loudness around -23 LUFS; one streaming platform's documentation normalises music to -14 LUFS and recommends a true peak below -1 dBTP. Set levels in a fixed order: balance the voice first (clip gain before effects; a volume line after them can carry keyframes), add music below it, then check the whole mix on a loudness meter. Normalising by peak alone makes clips match at their highest points while they can still sound uneven.
- **Evidence**: primary-source and platform-statement for the two orientation numbers; practitioner for the order. Targets differ by context and change over time; the target for short vertical platforms was not verified. Sources for guides disagree on target values.
- **Trade-off**: A loud-for-the-platform mix may be flatter than the dynamic version you prefer.
- **Does not hold when**: delivery is to a cinema or a broadcaster with its own specification, which overrides these numbers.

## 4.5 Masters, platform encodes and the export check
- **Principle**: Keep a high-quality master in an intermediate codec and make delivery encodes from it, because platforms re-encode uploads. (practitioner)
- **Moves**: Export the master at high quality, then create web and social versions at the project resolution and frame rate, in the delivery colour space; view the result on target devices. Very high bitrates often add waiting time without a visible gain, since platforms recompress. Use a quick export for client review and social uploads; use the full delivery route when you need control of codec, bitrate, frame rate, subtitles, colour space, audio routing, queued renders or an archive. Before export check the timeline is complete, no clip is offline, audio levels and picture area are right; set the range (whole timeline or a section) before adding a job to the render queue; one queue job per format with its own settings; after export, watch the whole file.
- **Evidence**: practitioner. Sources disagree on target bitrates, so no figure is restated; sources also disagree on whether a quick export respects in and out points, so test on a short sample. Check the current platform guidance before exporting.
- **Trade-off**: A master plus several encodes uses storage and time.
- **Does not hold when**: a single delivery with no re-use.

## 4.6 GIF, MP4 and transparency
- **Principle**: GIF loops everywhere but has few colours and heavy files; MP4 is lighter and more faithful but needs a video player, and many social platforms prefer it. Transparent video needs a codec that carries alpha, and many common formats and players do not keep or show it. (general)
- **Moves**: Use MP4 for animated social content and GIF only where looping image support is required. For transparency: use a high-quality alpha codec for editing and master files (most browsers do not play it); some browser families play specific alpha formats; PNG sequences keep straight alpha; GIF has only one-bit transparency; H.264/MP4 and common intermediate codecs without alpha carry none. Alpha can be straight (colour independent of opacity) or premultiplied (colour already scaled by alpha); premultiplied blends edges more cleanly and avoids halos, so choose the mode the destination needs and set the colour interpretation so the file keeps alpha. Open the exported file in a different player or editor to check the background is transparent.
- **Evidence**: general. Snapshot dated 2026-12-04; browser and player support changes, re-check before delivery. Forum reports say software may drop the RGB and alpha channels unless colour is set to straight (unmatted); unverified on your version.
- **Trade-off**: Alpha formats are bigger and less portable than flat video.
- **Does not hold when**: the clip sits on a known solid background; export it flat.
- **Risk**: Do not assume a video is transparent because the preview looked fine. Safe alternative: test the delivered file on the target platform.

## 4.7 Deliver a muted version too
- **Principle**: Many platforms start video without sound, so deliver a muted-ready version as well as the sound version. (general)
- **Moves**: Check first that the motion reads without audio, then add sound as a reinforcing layer; when the client's channels are unknown, export both. In looping playback the opening words can also work as the closing words, so test the seam.
- **Evidence**: general; autoplay rules of platforms change.
- **Trade-off**: Two versions double the check list.
- **Does not hold when**: the destination is a controlled screen with sound always on.

## 4.8 A call to action must be readable
- **Principle**: The call to action arrives after the logo or message has formed and stays long enough to be read. (general)
- **Moves**: Bring the text in with the same easing language as the rest, check it is readable on the smallest delivered format (a vertical phone frame), keep it sober so it does not compete with the brand, and hold it on screen long enough to read.
- **Evidence**: general. Hold duration and size are rules of thumb; verify on the target device.
- **Trade-off**: A longer hold costs runtime.
- **Does not hold when**: the call to action is spoken and also in the caption, with no on-screen text.
