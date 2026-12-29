## [2.9.0-dev.6.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.6.fork.2) (2026-12-29)

### 🐛 Bug Fixes

* **YouTube - Hold gesture:** Video plays at 2x speed while pressing with slide to seek, and the hold gesture can not be used together with slide to seek (#7264) ([9f75d9173](https://github.com/0xAnasEzz/morphe-patches/commit/9f75d9173))
* **YouTube - Hide layout components:** Members-only videos are not hidden in the feed if RenderNext draws them without calling the filter ([bab01c57a](https://github.com/0xAnasEzz/morphe-patches/commit/bab01c57a))
* **YouTube - Feed video actions:** Watch later and Add to queue buttons are missing on the feed cards that RenderNext draws with icons named by their resource (#7301) ([09ef9dc96](https://github.com/0xAnasEzz/morphe-patches/commit/09ef9dc96))
* **YouTube - Hide Shorts components:** "Hide action button labels" moves the action buttons down if the sound button is hidden (#7309) ([61447cd03](https://github.com/0xAnasEzz/morphe-patches/commit/61447cd03))
* **YouTube - Hide Shorts components:** Join and Subscribe buttons are not hidden if the server sends the parts of the Shorts overlay as separate elements (#7263) ([94bbdaded](https://github.com/0xAnasEzz/morphe-patches/commit/94bbdaded))
* **YouTube - Glass thumbnail badges:** Blurred area without a badge stays over the video that plays in the feed (#7307) ([75c504dcc](https://github.com/0xAnasEzz/morphe-patches/commit/75c504dcc))

## [2.9.0-dev.6.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.6.fork.1) (2026-12-29)

### ✨ New Features

* **YouTube / YT Music - Settings:** Combine more switches into lists ([ec6cd7714](https://github.com/0xAnasEzz/morphe-patches/commit/ec6cd7714))
* **YT Music:** Add Audio settings, move Smart downloads to Downloads ([8227d9e74](https://github.com/0xAnasEzz/morphe-patches/commit/8227d9e74))
* **YT Music - Translate comments:** Add translation provider and excluded languages ([6649bc4b2](https://github.com/0xAnasEzz/morphe-patches/commit/6649bc4b2))
* **YouTube / YT Music:** Add a Glass screen and liquid glass for YT Music ([5dc2b876a](https://github.com/0xAnasEzz/morphe-patches/commit/5dc2b876a))
* **YouTube - Interface ambient colors:** Light the comments panel that the feed cards open ([d03def2b4](https://github.com/0xAnasEzz/morphe-patches/commit/d03def2b4))
* **YouTube - Feed video menu:** Add Open channel shortcut (#7262) ([42188a6a4](https://github.com/0xAnasEzz/morphe-patches/commit/42188a6a4))
* **YouTube - Voice over translation:** Add source language for Yandex ([c669f614a](https://github.com/0xAnasEzz/morphe-patches/commit/c669f614a))

### 🐛 Bug Fixes

* **YouTube - Client side queue:** Queue panel is not updated after the Next button, so the previous video can not be removed (#7300) ([1661c33d7](https://github.com/0xAnasEzz/morphe-patches/commit/1661c33d7))
* **YouTube - Hide layout components:** "Hide Attributes section" does not hide the Music section if the video has a single song ([cfd472990](https://github.com/0xAnasEzz/morphe-patches/commit/cfd472990))
* **YouTube - Interface ambient colors:** Status bar keeps the light of the player over the glowing page while the player is minimized ([69a2d2e3c](https://github.com/0xAnasEzz/morphe-patches/commit/69a2d2e3c))
* **YouTube - Liquid glass:** Top bar of the Home feed is blurred instead of clear as the navigation bar ([3f1c7b2e3](https://github.com/0xAnasEzz/morphe-patches/commit/3f1c7b2e3))
* **YouTube - Glass player control buttons:** SponsorBlock skip buttons are darker than the other glass buttons ([fc3545739](https://github.com/0xAnasEzz/morphe-patches/commit/fc3545739))
* **YouTube - Navigation bar:** Disable the 'You' tab icon setting if the You button is in the toolbar (#7296) ([dba317850](https://github.com/0xAnasEzz/morphe-patches/commit/dba317850))
* **YouTube - MicroG support:** Remove "Open by default" links that cannot be turned on ([d29c77b55](https://github.com/0xAnasEzz/morphe-patches/commit/d29c77b55))

## [2.9.0-dev.5.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.5.fork.1) (2026-12-29)

### ✨ New Features

* **YouTube - SponsorBlock:** Show and undo your segment votes ([6c3deb08a](https://github.com/0xAnasEzz/morphe-patches/commit/6c3deb08a))
* **Reddit - Settings:** Group appearance settings on one page (#7275) ([19506f9cc](https://github.com/0xAnasEzz/morphe-patches/commit/19506f9cc))
* **YouTube Music - Third-party lyrics:** per-device offset, advanced parameters JSON (#7173) ([4f93ede90](https://github.com/0xAnasEzz/morphe-patches/commit/4f93ede90))
* **YouTube - Liquid glass:** Add an option to draw the glass top bar of the Home feed as liquid glass ([f6384c232](https://github.com/0xAnasEzz/morphe-patches/commit/f6384c232))
* **YouTube Music:** Cloud backup and sync for "Smart downloads" (#7246) ([f7040c3ec](https://github.com/0xAnasEzz/morphe-patches/commit/f7040c3ec))
* **YouTube:** Add `Shorts duration` patch (#7249) ([22c456d85](https://github.com/0xAnasEzz/morphe-patches/commit/22c456d85))
* **Reddit:** Show comments from users who blocked you (#7240) ([0ebb4b5d2](https://github.com/0xAnasEzz/morphe-patches/commit/0ebb4b5d2))
* **Reddit:** Add option to show the activity of hidden profiles (#7238) ([68b68110a](https://github.com/0xAnasEzz/morphe-patches/commit/68b68110a))

### 🐛 Bug Fixes

* **YouTube - Navigation bar:** Create a Short and Upload do nothing with "Swap Create button with Notifications button" (#7260) ([39f459022](https://github.com/0xAnasEzz/morphe-patches/commit/39f459022))
* **YouTube:** Buttons of the playback speed menu turn white and stay white after they are pressed (#4000) ([f43a5c438](https://github.com/0xAnasEzz/morphe-patches/commit/f43a5c438))
* **Reddit:** Keywords and Flair filters (#7236) ([9babe4770](https://github.com/0xAnasEzz/morphe-patches/commit/9babe4770))
* **YouTube - Casting:** Reduce quality drops on high-latency connections (#7235) ([7bcf46c32](https://github.com/0xAnasEzz/morphe-patches/commit/7bcf46c32))
* **YouTube - App refresh rate:** Refresh rate changes back during playback, or stays limited after the display was limited, such as with the power saving mode (#7271) ([b92b5dd87](https://github.com/0xAnasEzz/morphe-patches/commit/b92b5dd87))
* **YouTube - Restore old action bar:** Loading spinner stays in the fullscreen quick actions with the classic layouts (#6704) ([1bcefb854](https://github.com/0xAnasEzz/morphe-patches/commit/1bcefb854))
* **YouTube - Shorts action buttons:** Clear screen and download icons are not visible on a white video (#7241) ([8eced8ce3](https://github.com/0xAnasEzz/morphe-patches/commit/8eced8ce3))
* **YouTube - Hide Shorts components:** Join and Subscribe buttons are not hidden if the server turns on RenderNext outside of the element of the Shorts overlay (#7263) ([987e5a5b5](https://github.com/0xAnasEzz/morphe-patches/commit/987e5a5b5))
* **YouTube - Hold gesture:** Slide to seek does not work if the hold gesture is on (#7264) ([ebd3f04c4](https://github.com/0xAnasEzz/morphe-patches/commit/ebd3f04c4))
* **YouTube - Restore home feed:** Undo button is not shown if all toolbar icons are hidden (#7268) ([08b708e23](https://github.com/0xAnasEzz/morphe-patches/commit/08b708e23))
* **YouTube - Playback speed:** Shorts stay at the faster speed after holding and releasing, if YouTube has its own speed lock enabled for the account (#7270) ([d6e089479](https://github.com/0xAnasEzz/morphe-patches/commit/d6e089479))

## [2.9.0-dev.4.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.4.fork.2) (2026-12-29)

### ✨ New Features

* **Reddit - Post side panel:** Add refresh button to the post bottom sheet (#7257) ([d1abe3be1](https://github.com/0xAnasEzz/morphe-patches/commit/d1abe3be1))
* **Reddit:** Add `Post card style` patch (#7245) ([3db146275](https://github.com/0xAnasEzz/morphe-patches/commit/3db146275))
* **YouTube:** Add automatic fullscreen video alignment to avoid camera cutouts (#7165) ([8a6505d35](https://github.com/0xAnasEzz/morphe-patches/commit/8a6505d35))
* **YouTube - Glass player control buttons:** Draw the timestamp, chapter and most replayed labels of the seekbar thumbnails as glass or liquid glass, with the settings of the player buttons ([137ce9e0b](https://github.com/0xAnasEzz/morphe-patches/commit/137ce9e0b))

### 🐛 Bug Fixes

* **YouTube - Interface ambient colors:** Header of a playlist is black while it slides out with back, such as Watch later ([1560f8909](https://github.com/0xAnasEzz/morphe-patches/commit/1560f8909))
* **YouTube - Hide layout components:** "Unwatched" button of the channel videos is drawn over the player and the miniplayer (#7258) ([1fc959176](https://github.com/0xAnasEzz/morphe-patches/commit/1fc959176))
* **YouTube - Glass player control buttons:** Buttons show the last frame of the ended video if the miniplayer shows the next video with an element instead of a thumbnail (#7254) ([a6de9d1ea](https://github.com/0xAnasEzz/morphe-patches/commit/a6de9d1ea))
* **YouTube - Glass player control buttons:** Liquid glass of the miniplayer buttons is black instead of showing the video ([a5dfa4300](https://github.com/0xAnasEzz/morphe-patches/commit/a5dfa4300))
* **Reddit - Post quick buttons:** Run actions without showing the share sheet (#7252) ([ee58a0b37](https://github.com/0xAnasEzz/morphe-patches/commit/ee58a0b37))

## [2.9.0-dev.4.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.4.fork.1) (2026-12-28)

### ✨ New Features

* **YouTube Music - Hide layout components:** Add `Hide player arrows` setting (#7253) ([d861fa10b](https://github.com/0xAnasEzz/morphe-patches/commit/d861fa10b))
* **YouTube:** Add `Glass top bar` patch (#7239) ([4abf17227](https://github.com/0xAnasEzz/morphe-patches/commit/4abf17227))
* **Settings - Credits:** Blur the header and float the buttons ([39db4dea8](https://github.com/0xAnasEzz/morphe-patches/commit/39db4dea8))
* **YouTube - Captions:** Remember caption choices by channel (#6750) ([bcde0d870](https://github.com/0xAnasEzz/morphe-patches/commit/bcde0d870))
* **Reddit:** Add `Feed follows swiped posts` patch (#7234) ([d06a85572](https://github.com/0xAnasEzz/morphe-patches/commit/d06a85572))
* **YouTube - Glass player control buttons:** Add separate glass and liquid glass settings for the player buttons, miniplayer buttons, quick actions, skip buttons, swipe controls overlay and heatmap ([afe21b387](https://github.com/0xAnasEzz/morphe-patches/commit/afe21b387))

### 🐛 Bug Fixes

* **YouTube - Glass player control buttons:** Buttons show the last frame of the ended video instead of the thumbnail of the next video in the miniplayer, and while the next video loads (#7254) ([bcf1cd962](https://github.com/0xAnasEzz/morphe-patches/commit/bcf1cd962))
* **YouTube - Shorts action buttons:** Clear screen and download icons are huge on Shorts the app plays from its offline buffer (#7241) ([ae732d289](https://github.com/0xAnasEzz/morphe-patches/commit/ae732d289))
* **YouTube Music - Animated artwork:** Square dimming remains over the artwork on double tap seek (#7232) ([ca2f50dca](https://github.com/0xAnasEzz/morphe-patches/commit/ca2f50dca))
* **Reddit - Snap feed scrolling:** Feeds of communities do not snap (#7230) ([bb7547271](https://github.com/0xAnasEzz/morphe-patches/commit/bb7547271))
* **YouTube - Hide like count:** Like count is still shown below the video title (#7229) ([89d6aec2b](https://github.com/0xAnasEzz/morphe-patches/commit/89d6aec2b))
* **YouTube Music - Navigation bar:** Subscriptions dot is shown too high in the glass navigation bar (#7231) ([93b1d8c77](https://github.com/0xAnasEzz/morphe-patches/commit/93b1d8c77))
* **YouTube:** Black screen for several seconds when the app is opened offline (#7207) (#7228) ([80f6a944e](https://github.com/0xAnasEzz/morphe-patches/commit/80f6a944e))
* **MicroG support:** Use the new name of Morphe MicroG ([5f6f97528](https://github.com/0xAnasEzz/morphe-patches/commit/5f6f97528))
* **YouTube - Voice over translation:** Original audio is heard in short pauses of the voice (#7217) ([59857af73](https://github.com/0xAnasEzz/morphe-patches/commit/59857af73))
* **YouTube - Force RenderNext:** App crashes when a list is touched while one of its touch listeners is removed ([d6fc32f02](https://github.com/0xAnasEzz/morphe-patches/commit/d6fc32f02))
* **YouTube - Hide like count:** Like count is still shown in the video description (#7225) ([626291232](https://github.com/0xAnasEzz/morphe-patches/commit/626291232))
* **YouTube / YouTube Music - Video effects:** Video is zoomed for a moment when changing to a quality larger than the screen (#7212) ([a251cf444](https://github.com/0xAnasEzz/morphe-patches/commit/a251cf444))

## [2.9.0-dev.3.fork.4](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.3.fork.4) (2026-12-28)

### 🐛 Bug Fixes

* **YouTube - Casting:** Use the remote playback service for ad-free casting on root mount installation (#7178) ([0e4ad83e2](https://github.com/0xAnasEzz/morphe-patches/commit/0e4ad83e2))
* **YouTube - Snackbar:** Glass snackbar is black over a playing video, such as over a Short with its comments open (#7215) ([4e0e1a09c](https://github.com/0xAnasEzz/morphe-patches/commit/4e0e1a09c))
* **YouTube / YouTube Music - Video effects:** Video is zoomed for a moment when the quality changes (#7212) ([edd47aec2](https://github.com/0xAnasEzz/morphe-patches/commit/edd47aec2))

## [2.9.0-dev.3.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.3.fork.3) (2026-12-28)

### 🔧 Improvements

* **YouTube / YouTube Music - Glass:** Measure the navigation bar labels only when they change, and compare the copies of the video off the main thread ([364639bc9](https://github.com/0xAnasEzz/morphe-patches/commit/364639bc9))

### 🐛 Bug Fixes

* **YouTube / YouTube Music - Settings:** Switches turn back after one tap on some custom ROMs (#7200) ([542aa1fbc](https://github.com/0xAnasEzz/morphe-patches/commit/542aa1fbc))
* **YouTube - Hide layout components:** Hide Your videos and Playables rows on You tab (#7206) ([6f94aa647](https://github.com/0xAnasEzz/morphe-patches/commit/6f94aa647))

## [2.9.0-dev.3.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.3.fork.2) (2026-12-27)

### ✨ New Features

* **YouTube - Remove background playback restrictions:** Add option to show the media notification only in the background (#4206) ([7067430b8](https://github.com/0xAnasEzz/morphe-patches/commit/7067430b8))
* **YouTube Music:** Smart Downloads dashboard and Askmusic AI integration   (#7079) ([fff22a9b0](https://github.com/0xAnasEzz/morphe-patches/commit/fff22a9b0))
* **YouTube - Voice over translation:** Add voice setting and Yandex fallback switch ([8fb504a87](https://github.com/0xAnasEzz/morphe-patches/commit/8fb504a87))
* **YouTube - SponsorBlock:** Hide downvoted segments (#7186) ([9b6ab8817](https://github.com/0xAnasEzz/morphe-patches/commit/9b6ab8817))

### 🐛 Bug Fixes

* **YouTube - Glass player control buttons:** Minimizing the player lags while the thumbnail covers the video after returning to the app (#7190) ([f62a113bc](https://github.com/0xAnasEzz/morphe-patches/commit/f62a113bc))
* **YouTube - Comment search:** Search key of the keyboard does not search (#7197) ([9f1ed645b](https://github.com/0xAnasEzz/morphe-patches/commit/9f1ed645b))
* **YouTube - Navigation bar:** Black bar below the glass navigation bar in the Subscriptions tab (#7179) ([3ec4173e2](https://github.com/0xAnasEzz/morphe-patches/commit/3ec4173e2))
* **YouTube - Glass player control buttons:** Buttons show the last frame of the video instead of the thumbnail after returning to the app (#7190) ([b4302b94b](https://github.com/0xAnasEzz/morphe-patches/commit/b4302b94b))
* **YouTube - Glass menus:** Player menu cannot be read in fullscreen with the light theme (#7185) ([2328a4d04](https://github.com/0xAnasEzz/morphe-patches/commit/2328a4d04))

## [2.9.0-dev.3.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.3.fork.1) (2026-12-27)

### ✨ New Features

* **YouTube Music:** Share song and collection playback in Jam sessions (#5791) ([1348e7b49](https://github.com/0xAnasEzz/morphe-patches/commit/1348e7b49))
* **YouTube - Voice over translation:** Sign in to Yandex with a token ([0b795a82f](https://github.com/0xAnasEzz/morphe-patches/commit/0b795a82f))
* **YouTube - Voice over translation:** Export the Yandex settings ([c9ec8c796](https://github.com/0xAnasEzz/morphe-patches/commit/c9ec8c796))
* **YouTube Music - Discord Rich Presence:** Show the cover and album of device files (#7182) ([e416ec317](https://github.com/0xAnasEzz/morphe-patches/commit/e416ec317))
* **YouTube - Voice over translation:** Add Yandex voices (#7142) ([fd1db5a24](https://github.com/0xAnasEzz/morphe-patches/commit/fd1db5a24))
* **YouTube - Hide layout components:** Add "Hide Your videos" setting (#7175) ([34117046d](https://github.com/0xAnasEzz/morphe-patches/commit/34117046d))
* **YouTube Music - Crossfade:** Support MicroG stream spoofing and SABR (#7132) ([9291a28e3](https://github.com/0xAnasEzz/morphe-patches/commit/9291a28e3))

### 🐛 Bug Fixes

* **YouTube Music - Third-party lyrics:** Look up third-party lyrics again after a failed request ([50117da2e](https://github.com/0xAnasEzz/morphe-patches/commit/50117da2e))
* **YouTube - Client side queue:** Fall through to stock Previous/Next outside the queue (#7181) ([f3cb3cb7e](https://github.com/0xAnasEzz/morphe-patches/commit/f3cb3cb7e))
* **YouTube - Return YouTube Dislike:** Feed thumbnail like count is lost while the top of a card with a cut off title is above the list ([3ba3c90dd](https://github.com/0xAnasEzz/morphe-patches/commit/3ba3c90dd))
* **YouTube - Glass thumbnail badges:** Badge of a Short is not glass while the Short plays in the feed ([cb88ad264](https://github.com/0xAnasEzz/morphe-patches/commit/cb88ad264))
* **YouTube - Glass thumbnail badges:** Badges of Shorts, live videos, mixes and playlists are not glass ([82b6e841f](https://github.com/0xAnasEzz/morphe-patches/commit/82b6e841f))
* **YouTube - Glass thumbnail badges:** Corners of the view and like count badges differ from the duration badge while the thumbnail is not loaded ([8eb27b7e4](https://github.com/0xAnasEzz/morphe-patches/commit/8eb27b7e4))
* **YouTube - Feed badges:** Badges are missing on Shorts, or shown below the thumbnail, if a card draws its texts itself ([b3e5b56b9](https://github.com/0xAnasEzz/morphe-patches/commit/b3e5b56b9))
* **YouTube - Return YouTube Dislike:** Feed thumbnail like count is shown on a live video if a mix of it is shown too ([b62404cff](https://github.com/0xAnasEzz/morphe-patches/commit/b62404cff))
* **YouTube:** Handle community shelf images and inline post text (#7133) ([f11daa983](https://github.com/0xAnasEzz/morphe-patches/commit/f11daa983))
* **Reddit - Theme:** Apply custom colors to settings, legacy screens and confirmation dialogs (#7135) ([155e9f8a3](https://github.com/0xAnasEzz/morphe-patches/commit/155e9f8a3))
* **YouTube Music - Apple Music player:** Fix play/pause icon disappearing (#7149) ([48e7e5440](https://github.com/0xAnasEzz/morphe-patches/commit/48e7e5440))

### 🚀 Updated App Support

* **YouTube Music:** Add support for `9.40.51` ([21f399876](https://github.com/0xAnasEzz/morphe-patches/commit/21f399876))
* **YouTube:** Add support for `21.40.166` ([c6324b0f8](https://github.com/0xAnasEzz/morphe-patches/commit/c6324b0f8))
* **YouTube:** Add experimental support for `21.51.370` ([9aa99cb94](https://github.com/0xAnasEzz/morphe-patches/commit/9aa99cb94))

## [2.9.0-dev.1.fork.5](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.1.fork.5) (2026-12-27)

### ✨ New Features

* **YouTube Music - Spectrogram:** Add button location setting (#7121) ([434a19fbf](https://github.com/0xAnasEzz/morphe-patches/commit/434a19fbf))
* **YouTube Music - Third-party lyrics:** Add option to keep brackets on background vocals, scroll animation preview, custom font live reload, and lyrics UI fixes (#7134) ([cb6ce4f74](https://github.com/0xAnasEzz/morphe-patches/commit/cb6ce4f74))

### 🐛 Bug Fixes

* **Reddit - Customize navigation bar:** Solid strip appears behind the floating bar (#7122) ([24347bf17](https://github.com/0xAnasEzz/morphe-patches/commit/24347bf17))
* **YouTube:** App crashes again and again when a video is opened on devices whose graphics driver cannot copy the video (#6831) ([f99bdaacc](https://github.com/0xAnasEzz/morphe-patches/commit/f99bdaacc))
* **YouTube - Hide layout components:** "Hide posts shelf" of the channel page also hides the posts shelf of the home feed (#7053) ([26fc853f5](https://github.com/0xAnasEzz/morphe-patches/commit/26fc853f5))
* **YouTube - Liquid glass:** App crashes in fullscreen if only some of the quick actions can be drawn as liquid glass (#7168) ([b9b9ebf47](https://github.com/0xAnasEzz/morphe-patches/commit/b9b9ebf47))

## [2.9.0-dev.1.fork.4](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.1.fork.4) (2026-12-27)

### ✨ New Features

* **YouTube:** Add `Uncensor thumbnails` patch (#7145) (#7157) ([ce09f723e](https://github.com/0xAnasEzz/morphe-patches/commit/ce09f723e))

### 🐛 Bug Fixes

* **YouTube - Hide layout components:** "Hide posts shelf" of the channel page also hides the posts shelf of the Subscriptions tab (#7053) ([46d566c7d](https://github.com/0xAnasEzz/morphe-patches/commit/46d566c7d))
* **YouTube:** Video volume stays lowered or muted after a seek or in the next videos when it was changed during a voice over translation or a mute (#6476) ([8e4cedc1a](https://github.com/0xAnasEzz/morphe-patches/commit/8e4cedc1a))
* **YouTube - Snackbar:** Sharp text of the page shows through the glass snackbar while it fades in with the enhanced ambient mode (#6416) ([90b2c432e](https://github.com/0xAnasEzz/morphe-patches/commit/90b2c432e))
* **YouTube - Liquid glass:** Glass is gray with black holes over the watch page while the enhanced ambient mode is shown (#6416) ([424b03f3e](https://github.com/0xAnasEzz/morphe-patches/commit/424b03f3e))

## [2.9.0-dev.1.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.1.fork.3) (2026-12-26)

### 🐛 Bug Fixes

* **YouTube - Open channel from live avatar:** Live avatar of the Shorts player opens the live stream (#7144) ([77b981ec4](https://github.com/0xAnasEzz/morphe-patches/commit/77b981ec4))
* **YouTube - Glass menus:** Text behind the menus is not blurred while the enhanced ambient mode is shown and the system blur is off (#6416) ([3d5b69015](https://github.com/0xAnasEzz/morphe-patches/commit/3d5b69015))
* **YouTube:** Related videos open halfway and cover the seekbar of the fullscreen player when their panel has no filter bar (#5871) ([2c53dd003](https://github.com/0xAnasEzz/morphe-patches/commit/2c53dd003))

## [2.9.0-dev.1.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.1.fork.2) (2026-12-26)

### ✨ New Features

* **YouTube:** Add glass and liquid glass to the snackbar and to the heatmap shown while seeking (#7136) ([f7463eb1f](https://github.com/0xAnasEzz/morphe-patches/commit/f7463eb1f))
* **YouTube Music:** Restyle lyrics settings and playback speed sheet ([89a7e03bb](https://github.com/0xAnasEzz/morphe-patches/commit/89a7e03bb))
* Use settings screens and shared controls instead of custom dialogs ([f51c580cc](https://github.com/0xAnasEzz/morphe-patches/commit/f51c580cc))
* **YouTube - Liquid glass:** Replace the settings dialog with a settings screen ([053870d72](https://github.com/0xAnasEzz/morphe-patches/commit/053870d72))
* **YouTube - Playback speed:** Add Instagram Reels-style 2x speed lock in Shorts (#6811) ([796f0c27a](https://github.com/0xAnasEzz/morphe-patches/commit/796f0c27a))
* **YouTube:** Add `Live stream calendar` patch (#6970) ([3d8d26bf7](https://github.com/0xAnasEzz/morphe-patches/commit/3d8d26bf7))

### 🐛 Bug Fixes

* **YouTube - Miniplayer:** Miniplayer is behind the system navigation buttons while the navigation bar is hidden on scroll ([a84393afd](https://github.com/0xAnasEzz/morphe-patches/commit/a84393afd))
* **YouTube - Miniplayer:** App stops answering touches when a video is opened while the miniplayer is being dismissed ([72785fc3d](https://github.com/0xAnasEzz/morphe-patches/commit/72785fc3d))
* **YouTube - Hide layout components:** "Unwatched videos" does not filter the related videos (#7095) ([5a2b4214a](https://github.com/0xAnasEzz/morphe-patches/commit/5a2b4214a))
* **YouTube Music:** Back does not close fullscreen lyrics, line selection and login pages ([e4391eb28](https://github.com/0xAnasEzz/morphe-patches/commit/e4391eb28))
* **YouTube - Restore original titles:** Text of a notification is replaced with the title of its video, which breaks its emojis (#7084) ([35a1ae76b](https://github.com/0xAnasEzz/morphe-patches/commit/35a1ae76b))
* **YouTube:** Page stays black for seconds while a shelf with many Shorts is measured, such as in the history (#7076) ([40cd825cf](https://github.com/0xAnasEzz/morphe-patches/commit/40cd825cf))
* **YouTube Music - Glass miniplayer:** Scale progress bar to the card inset instead of clipping it (#7123) ([a375c0bbb](https://github.com/0xAnasEzz/morphe-patches/commit/a375c0bbb))
* **YouTube Music - Glass Navigation Bar:** Show Downloads button indicator in navigation bar when active (#7124) ([b926718d1](https://github.com/0xAnasEzz/morphe-patches/commit/b926718d1))

### 🚀 Updated App Support

* **Reddit:** Add experimental support for `2026.52.0` ([72e32cf3c](https://github.com/0xAnasEzz/morphe-patches/commit/72e32cf3c))

## [2.9.0-dev.1.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.9.0-dev.1.fork.1) (2026-12-26)

### ✨ New Features

* **YouTube / YT Music - Settings:** Combine related switches into lists (#7091) ([2d85ada48](https://github.com/0xAnasEzz/morphe-patches/commit/2d85ada48))
* **YouTube:** Add setting to disable the Litho thread limit (#7076) ([1927c9011](https://github.com/0xAnasEzz/morphe-patches/commit/1927c9011))
* **YouTube Music - Navigation bar:** Add Subscriptions button (#7098) ([5c3f57a7c](https://github.com/0xAnasEzz/morphe-patches/commit/5c3f57a7c))
* **YouTube Music - Navigation bar:** Add setting to open Home on back before the app is closed (#7097) ([d23ccbe53](https://github.com/0xAnasEzz/morphe-patches/commit/d23ccbe53))
* **YouTube - Captions:** Save translated captions with downloaded videos (#7082) ([0d683cf14](https://github.com/0xAnasEzz/morphe-patches/commit/0d683cf14))

### 🐛 Bug Fixes

* **YouTube - Downloads:** Saved videos played from a saved playlist always start at 0:00 (#6289) ([5bb60d65c](https://github.com/0xAnasEzz/morphe-patches/commit/5bb60d65c))
* **YouTube - Downloads:** Minimal miniplayer has no title and channel while a saved video plays ([997ce736b](https://github.com/0xAnasEzz/morphe-patches/commit/997ce736b))
* **YouTube Music - Navigation bar:** Show selected tab indicator in merged glass bar (#7088) ([a0e04bf7a](https://github.com/0xAnasEzz/morphe-patches/commit/a0e04bf7a))
* **YouTube - Captions:** Keep stable blocks centered and reduce interruptions (#7115) ([c64847c4f](https://github.com/0xAnasEzz/morphe-patches/commit/c64847c4f))
* **YouTube - Hide layout components:** Live chat opened in fullscreen stays blank and ignores "Show all live chat messages", log the steps of the live chat (#6561) ([33ed01f24](https://github.com/0xAnasEzz/morphe-patches/commit/33ed01f24))

## [2.8.0-fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-fork.2) (2026-12-26)

### ✨ New Features

* **YouTube - DeArrow:** Remove the "Show unblurred thumbnails" setting, thumbnails that YouTube blurs as sensitive content always stay blurred ([3a69292c8](https://github.com/0xAnasEzz/morphe-patches/commit/3a69292c8))

### 🐛 Bug Fixes

* **YouTube - Liquid glass:** Dark tint of the thumbnail badges and the navigation bar is still visible with the tint set to 0% ([583936773](https://github.com/0xAnasEzz/morphe-patches/commit/583936773))
* **YouTube - Hide layout components:** Live chat stays blank and ignores "Show all live chat messages" if the player goes to fullscreen while the chat loads (#6561) ([8425be10f](https://github.com/0xAnasEzz/morphe-patches/commit/8425be10f))
* **YouTube:** App freezes for seconds when going back from a page whose shelf is still being laid out, such as from the history (#7076) ([a85de9e9f](https://github.com/0xAnasEzz/morphe-patches/commit/a85de9e9f))
* **YouTube - Hide Shorts components:** "Hide Save button" does not hide the save item of the Shorts player menu (#7106) ([2c0a17cb8](https://github.com/0xAnasEzz/morphe-patches/commit/2c0a17cb8))
* **YouTube - Open links externally:** Links open in the web view page of the app instead of the browser (#7096) ([b6f97fc76](https://github.com/0xAnasEzz/morphe-patches/commit/b6f97fc76))
* **YouTube - Liquid glass:** System navigation bar cuts off the bottom of the navigation bar in the Shorts player (#7087) ([929bc5aed](https://github.com/0xAnasEzz/morphe-patches/commit/929bc5aed))

## [2.8.0-fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-fork.1) (2026-12-25)

### ✨ New Features

* **YouTube Music - Spectrogram:** Add a live spectrogram page (#7062) ([405b2456f](https://github.com/0xAnasEzz/morphe-patches/commit/405b2456f))
* **YouTube Music:** Add `Show upload date` patch (#7018) ([f722055a2](https://github.com/0xAnasEzz/morphe-patches/commit/f722055a2))
* **YouTube / YT Music:** Add `Translate comments` patch (#7044) ([8085451f9](https://github.com/0xAnasEzz/morphe-patches/commit/8085451f9))
* **YouTube Music - Miniplayer:** Add option to show progress bar when miniplayer is at top (#6958) ([fb05bd852](https://github.com/0xAnasEzz/morphe-patches/commit/fb05bd852))
* **YouTube - Hide Shorts components:** Hide Gemini and direct message top icons (#7042) ([0617a0269](https://github.com/0xAnasEzz/morphe-patches/commit/0617a0269))
* **YouTube - Series tracker:** Hide and restore individual episodes (#7029) ([6b712d43d](https://github.com/0xAnasEzz/morphe-patches/commit/6b712d43d))
* **Reddit - Change start page:** Add option to open the Latest feed (#7080) ([70add6ee0](https://github.com/0xAnasEzz/morphe-patches/commit/70add6ee0))
* **YouTube - Player:** Tint player icons with the selected theme color (#7020) ([22a48a74e](https://github.com/0xAnasEzz/morphe-patches/commit/22a48a74e))
* **YouTube - Navigation bar:** Match glass player controls outline (#6963) ([4a6f733b6](https://github.com/0xAnasEzz/morphe-patches/commit/4a6f733b6))
* **Reddit:** Add `Auto captions` patch (#6988) ([6ee5630ac](https://github.com/0xAnasEzz/morphe-patches/commit/6ee5630ac))
* **YouTube - Hide layout components:** Add your own text to the comments carousel and You menu filters (#6959) ([1d14f0eaa](https://github.com/0xAnasEzz/morphe-patches/commit/1d14f0eaa))
* **YouTube - Niconico comments:** Add a color for translated comments (#6951) ([116cf6dcc](https://github.com/0xAnasEzz/morphe-patches/commit/116cf6dcc))
* **YouTube - Force animations:** Add "Animate search bar cursor" setting, and draw fewer frames while the cursor of the search bar fades ([ee26db043](https://github.com/0xAnasEzz/morphe-patches/commit/ee26db043))

### 🐛 Bug Fixes

* **YouTube - Restore original titles:** Title stays translated if the server sends it with damaged emojis, such as in the notifications (#7084) ([6f44b7e47](https://github.com/0xAnasEzz/morphe-patches/commit/6f44b7e47))
* **YouTube - Liquid glass:** Tab under the lens does not open if the finger is let go away from the navigation bar (#7083) ([288a96bed](https://github.com/0xAnasEzz/morphe-patches/commit/288a96bed))
* **YouTube - Disable auto feed refresh:** The "You" tab reloads when going back from the history or a playlist, also if nothing was edited (#7076) ([4ee75493d](https://github.com/0xAnasEzz/morphe-patches/commit/4ee75493d))
* **YouTube - Casting:** YouTube starts in the background when another app plays media (#7078) ([9973a9d71](https://github.com/0xAnasEzz/morphe-patches/commit/9973a9d71))
* **YouTube - Liquid glass:** Glass of the player buttons falls behind the video (#7077) ([d4e3a0dad](https://github.com/0xAnasEzz/morphe-patches/commit/d4e3a0dad))
* **YouTube - Disable auto feed refresh:** The "You" tab, channels and playlists reload when going back to them (#7076) ([5bafd415b](https://github.com/0xAnasEzz/morphe-patches/commit/5bafd415b))
* **YouTube - Theme:** Light-mode related video and avatar-glow cards blend into white pages (#7051) ([5d4af0df8](https://github.com/0xAnasEzz/morphe-patches/commit/5d4af0df8))
* **YouTube Music - Casting:** Next track starts twice on UPnP speakers, and Cast devices keep showing the first track (#7052) ([0cd07a1ae](https://github.com/0xAnasEzz/morphe-patches/commit/0cd07a1ae))
* **YouTube - Captions:** Use uploaded regional captions for the secondary language (#7066) ([724822df8](https://github.com/0xAnasEzz/morphe-patches/commit/724822df8))
* **YouTube - Feed card layout:** Channel avatar of live channels and collaborations is missing (#7063) ([7ab82c938](https://github.com/0xAnasEzz/morphe-patches/commit/7ab82c938))
* **YouTube - Hide layout components:** "Hide community posts" ignores the new post cards, and uses the setting of the home feed for the posts loaded behind the player (#7053) ([9b97d397c](https://github.com/0xAnasEzz/morphe-patches/commit/9b97d397c))
* **YouTube - Hide ads:** Episodes of the show pages are hidden (#7055) ([b99ba8e0b](https://github.com/0xAnasEzz/morphe-patches/commit/b99ba8e0b))
* **YouTube - Hold gesture:** Launcher fails to open if all of its actions are enabled (#7049) ([ba977e90a](https://github.com/0xAnasEzz/morphe-patches/commit/ba977e90a))
* **YouTube Music - Downloads:** 1080p is saved in 720p if the AV1 decoder stops at 720p (#7058) ([53740150b](https://github.com/0xAnasEzz/morphe-patches/commit/53740150b))
* **YouTube - Captions:** Prefer uploaded regional captions over auto-generated captions (#7064) ([8e2f73aa4](https://github.com/0xAnasEzz/morphe-patches/commit/8e2f73aa4))

## [2.8.0-dev.6.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.6.fork.1) (2026-12-25)

### ✨ New Features

* **YouTube / YT Music - Discord Rich Presence:** Show animated discord presence status images (#7060) ([2df93d102](https://github.com/0xAnasEzz/morphe-patches/commit/2df93d102))

### 🐛 Bug Fixes

* **YouTube Music - Gemini support for Android Auto:** Improve search result matching (#7000) ([850b3c846](https://github.com/0xAnasEzz/morphe-patches/commit/850b3c846))
* **GmsCore support:** No notifications after MicroG is reinstalled (#7036) ([6fd4abbc8](https://github.com/0xAnasEzz/morphe-patches/commit/6fd4abbc8))

## [2.8.0-dev.5.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.5.fork.3) (2026-12-25)

### 🐛 Bug Fixes

* **YouTube - SponsorBlock:** Skip buttons are misplaced the first time fullscreen is opened, and appear and disappear without a fade ([53ca0b631](https://github.com/0xAnasEzz/morphe-patches/commit/53ca0b631))
* **YouTube - Hide layout components:** "Hide community posts" of the home feed also hides the posts of other pages, and the setting of channels hides the Posts tab (#7053) ([c4928a87c](https://github.com/0xAnasEzz/morphe-patches/commit/c4928a87c))
* **YouTube - Navigation bar:** Navigation bar stays out of the screen after dragging the miniplayer to dismiss it (#7037) ([566e3a3d4](https://github.com/0xAnasEzz/morphe-patches/commit/566e3a3d4))
* **YouTube:** Feed videos are cut off if they are scrolled while exiting fullscreen with RenderNext ([8311491ae](https://github.com/0xAnasEzz/morphe-patches/commit/8311491ae))
* **YouTube - Glass thumbnail badges:** Liquid glass cannot be seen as it is drawn together with the blur ([58449e005](https://github.com/0xAnasEzz/morphe-patches/commit/58449e005))
* **YouTube:** View and like count badges are shifted if the app shows an icon beside the duration of the thumbnail ([976a2eae2](https://github.com/0xAnasEzz/morphe-patches/commit/976a2eae2))

## [2.8.0-dev.5.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.5.fork.2) (2026-12-24)

### 🐛 Bug Fixes

* **YouTube - Glass thumbnail badges:** Use the same detection for the blur and the liquid glass, and log why a badge is not glass (#7003) (#7026) ([de36b15f3](https://github.com/0xAnasEzz/morphe-patches/commit/de36b15f3))
* **YouTube - Glass thumbnail badges:** Badges of the Shorts in the search results are black (#7003) ([609337ba5](https://github.com/0xAnasEzz/morphe-patches/commit/609337ba5))
* **YouTube - Glass thumbnail badges:** Music note or glass of the duration badge is lost in horizontal lists (#7003) ([991c440f4](https://github.com/0xAnasEzz/morphe-patches/commit/991c440f4))
* **YouTube - Glass thumbnail badges:** Badges are black over a video that plays in the feed if the video of the card is not known (#7026) ([a88e0878e](https://github.com/0xAnasEzz/morphe-patches/commit/a88e0878e))
* **YouTube - Theme:** Feed cards do not stand out from the white page with the light theme (#6886) ([703dfaebf](https://github.com/0xAnasEzz/morphe-patches/commit/703dfaebf))
* **YouTube - Theme:** Light theme background is pink if the app was last used with the dark theme (#6886) ([12ddc06da](https://github.com/0xAnasEzz/morphe-patches/commit/12ddc06da))
* **MicroG support:** Rename "GmsCore support" patch to "MicroG support" ([4a2f95e7a](https://github.com/0xAnasEzz/morphe-patches/commit/4a2f95e7a))
* **YouTube - Navigation bar:** Navigation bar hidden by scrolling stays hidden after opening or closing a page (#7037) ([f557323ec](https://github.com/0xAnasEzz/morphe-patches/commit/f557323ec))
* **YouTube:** Large empty space below the Shorts if RenderNext does not measure them again (#6878) ([077d77efc](https://github.com/0xAnasEzz/morphe-patches/commit/077d77efc))
* **YouTube - Interface ambient colors:** Feed cards without the avatar glow do not stand out from the page with the light theme (#6886) ([d1a6577e9](https://github.com/0xAnasEzz/morphe-patches/commit/d1a6577e9))
* **YouTube - Feed card layout:** Shapes of the avatar can be seen in the avatar glow of the cards (#6886) ([3003d6ceb](https://github.com/0xAnasEzz/morphe-patches/commit/3003d6ceb))
* **YouTube - Glass thumbnail badges:** Duration badges are not glass in horizontal lists until the list is scrolled back (#7003) ([70d523350](https://github.com/0xAnasEzz/morphe-patches/commit/70d523350))
* **YouTube - Open Shorts in regular player:** Comments are sent with a time of the video, unlike in the Shorts player ([6735f15b2](https://github.com/0xAnasEzz/morphe-patches/commit/6735f15b2))
* **YouTube - Glass thumbnail badges:** Badges are black over a video that plays in the feed if the window blur is turned off (#7026) ([2d3fbda5a](https://github.com/0xAnasEzz/morphe-patches/commit/2d3fbda5a))
* **YouTube - Navigation bar:** Navigation bar stays hidden in all pages if the AI search results are closed while they hide it (#7037) ([c2eaa28af](https://github.com/0xAnasEzz/morphe-patches/commit/c2eaa28af))
* **YouTube - Interface ambient colors:** Gray text is hard to read over a bright light on a dark page ([aad885dc6](https://github.com/0xAnasEzz/morphe-patches/commit/aad885dc6))
* **YouTube - Restore old video action bar:** Title of the player in fullscreen uses the old font with the classic layouts (#7034) ([891175445](https://github.com/0xAnasEzz/morphe-patches/commit/891175445))
* **YouTube - Restore original titles:** Large empty space below the Shorts if the list creates their cells again (#6878) ([9a753daa3](https://github.com/0xAnasEzz/morphe-patches/commit/9a753daa3))
* **YouTube - Liquid glass:** Miniplayer buttons are drawn as glass if the glass player controls are turned off (#7026) ([9ad1c903b](https://github.com/0xAnasEzz/morphe-patches/commit/9ad1c903b))
* **YouTube - Glass thumbnail badges:** Time left of music videos is cut off (#7003) ([77f0a9331](https://github.com/0xAnasEzz/morphe-patches/commit/77f0a9331))
* **YouTube - Feed card layout:** Avatar glow of the cards looks like a stretched avatar (#6886) ([041a29ca2](https://github.com/0xAnasEzz/morphe-patches/commit/041a29ca2))
* **YouTube - Interface ambient colors:** Color change of one bar also changes the other bars ([7801832eb](https://github.com/0xAnasEzz/morphe-patches/commit/7801832eb))
* **YouTube - Interface ambient colors:** Filter bar is not lit if its color is not the color of the page (#6886) ([3b3e2163a](https://github.com/0xAnasEzz/morphe-patches/commit/3b3e2163a))
* **YouTube - Theme:** Avatar glow of the feed cards is white with a light theme color (#6886) ([71afead45](https://github.com/0xAnasEzz/morphe-patches/commit/71afead45))
* **YouTube - Theme:** Status bar is lighter than the page with a light theme color ([9a98768bf](https://github.com/0xAnasEzz/morphe-patches/commit/9a98768bf))
* **YouTube - Theme:** Material You colors do not follow a change of the system colors while the app is open (#6886) ([fe6baeeea](https://github.com/0xAnasEzz/morphe-patches/commit/fe6baeeea))

## [2.8.0-dev.5.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.5.fork.1) (2026-12-24)

### ✨ New Features

* **YouTube / YouTube Music - Spoof video streams:** Add "Morphe MicroG stream spoofing" (#7017) ([b897132f7](https://github.com/0xAnasEzz/morphe-patches/commit/b897132f7))
* **GmsCore support:** Use Morphe MicroG 8.0 with package name `app.morphe.android.gms` (#6876) ([47f83cc11](https://github.com/0xAnasEzz/morphe-patches/commit/47f83cc11))

### 🐛 Bug Fixes

* **YouTube - Liquid glass:** Badges over a video that plays in the feed are only blurred (#7003) ([c5b1e20ba](https://github.com/0xAnasEzz/morphe-patches/commit/c5b1e20ba))
* **YouTube - Liquid glass:** Text of the badges, the miniplayer and the navigation bar is hard to read over some contents ([b15c5fc31](https://github.com/0xAnasEzz/morphe-patches/commit/b15c5fc31))
* **YouTube - Liquid glass:** Touching the navigation bar with a second finger presses another button while the lens is dragged ([2618182ac](https://github.com/0xAnasEzz/morphe-patches/commit/2618182ac))
* **YouTube - Liquid glass:** Play and pause button of the minimal miniplayer is too large (#7027) ([e954a3538](https://github.com/0xAnasEzz/morphe-patches/commit/e954a3538))
* **YouTube - Liquid glass:** Player buttons are drawn as glass if the glass player controls are turned off (#7026) ([188aff055](https://github.com/0xAnasEzz/morphe-patches/commit/188aff055))
* **YouTube - Glass thumbnail badges:** Badges of Shorts are black if the gradient over the thumbnail is found first (#7003) ([27ee40c59](https://github.com/0xAnasEzz/morphe-patches/commit/27ee40c59))
* **YouTube - Open videos fullscreen:** Shorts and videos that play in the feed also open the fullscreen player (#6136) ([db1762615](https://github.com/0xAnasEzz/morphe-patches/commit/db1762615))
* **YouTube - Interface ambient colors:** Feed cards with the avatar glow do not stand out from the page with the light theme (#6886) ([52dd236b5](https://github.com/0xAnasEzz/morphe-patches/commit/52dd236b5))
* **YouTube:** Buttons of the top bar are invisible with the light theme after leaving Shorts (#7016) ([f619ccfa4](https://github.com/0xAnasEzz/morphe-patches/commit/f619ccfa4))
* **YouTube - Playback speed:** Video resumed after closing Shorts plays at the default Shorts speed, and a video opened from a Short at the speed of the previous video (#7005) ([3eda88825](https://github.com/0xAnasEzz/morphe-patches/commit/3eda88825))
* **YouTube Music - Navigation bar:** Extension does not compile because of a missing method declaration (#7010) ([a196a296e](https://github.com/0xAnasEzz/morphe-patches/commit/a196a296e))
* **YouTube - Restore original titles:** Large empty space below the Shorts of the Subscriptions tab with RenderNext (#6878) ([6cb809c4b](https://github.com/0xAnasEzz/morphe-patches/commit/6cb809c4b))
* **YouTube - Ambient mode:** Comment box does not follow the light after the comments of a feed card are opened ([5546a2b9e](https://github.com/0xAnasEzz/morphe-patches/commit/5546a2b9e))
* **YouTube - Glass thumbnail badges:** Time of the duration badge does not change and badges are empty while a video plays in the feed (#6994) ([577f2c9ca](https://github.com/0xAnasEzz/morphe-patches/commit/577f2c9ca))
* **YouTube - Glass thumbnail badges:** Corners of joined badges are wrong over videos and with liquid glass ([b605a589f](https://github.com/0xAnasEzz/morphe-patches/commit/b605a589f))
* **YouTube - Glass thumbnail badges:** Badges of Shorts are black while the Short does not play (#7003) ([4b0f58e75](https://github.com/0xAnasEzz/morphe-patches/commit/4b0f58e75))
* **YouTube - Hide Shorts components:** Double tap on the sound of a Short opens the page of the sound instead of liking (#5641) ([8b69b9802](https://github.com/0xAnasEzz/morphe-patches/commit/8b69b9802))
* **YouTube - Captions:** Captions turn on for every video after updating (#6913) ([b7275c0c8](https://github.com/0xAnasEzz/morphe-patches/commit/b7275c0c8))
* **YouTube Music:** Search button disappearing from top bar ([4c97bd863](https://github.com/0xAnasEzz/morphe-patches/commit/4c97bd863))
* **YouTube - AI channel filter:** Channel cannot be submitted if YouTube sends no details of the video (#6177) ([6e89bc0ea](https://github.com/0xAnasEzz/morphe-patches/commit/6e89bc0ea))
* **YouTube - Glass player controls:** Swipe controls overlay has no glass (#7014) ([bd60de169](https://github.com/0xAnasEzz/morphe-patches/commit/bd60de169))
* **YouTube - Miniplayer:** Default miniplayer pauses when it is dragged off screen with "Pause playback with horizontal drag" turned off (#6995) ([fc549a772](https://github.com/0xAnasEzz/morphe-patches/commit/fc549a772))
* **YouTube - Return YouTube Dislike:** Dislikes are not shown with RenderNext if "Hide like count" is on (#7007) ([6e14c2343](https://github.com/0xAnasEzz/morphe-patches/commit/6e14c2343))
* **YouTube - Hide layout components:** "Hide links preview" does not hide the links of a channel with RenderNext (#7001) ([1da4fb3a5](https://github.com/0xAnasEzz/morphe-patches/commit/1da4fb3a5))

## [2.8.0-dev.3.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.3.fork.3) (2026-12-24)

### ✨ New Features

* **YouTube Music - SponsorBlock:** Tap the skip notification to undo the skip (#6991) ([739d663d4](https://github.com/0xAnasEzz/morphe-patches/commit/739d663d4))

### 🐛 Bug Fixes

* **YouTube - Force RenderNext:** Channel header is missing if a channel link opens the app (#6999) ([0fd64883d](https://github.com/0xAnasEzz/morphe-patches/commit/0fd64883d))
* **YouTube - Voice over translation:** Edge voices stay silent ([6bf19f455](https://github.com/0xAnasEzz/morphe-patches/commit/6bf19f455))
* **YouTube - Restore original titles:** Downloads in the You tab shows the title of the last downloaded video (#6923) ([3f2188b3c](https://github.com/0xAnasEzz/morphe-patches/commit/3f2188b3c))
* **YouTube - SponsorBlock:** Skip buttons move to the side when the player controls hide (#6984) ([280a02c43](https://github.com/0xAnasEzz/morphe-patches/commit/280a02c43))
* **YouTube - Disable auto feed refresh:** Feed autoplay starts above the Shorts player when returning to the app ([92d0ee148](https://github.com/0xAnasEzz/morphe-patches/commit/92d0ee148))
* **YouTube - Restore old video action bar:** Title of the description uses the old font with the classic layouts (#6979) ([23c2e71f0](https://github.com/0xAnasEzz/morphe-patches/commit/23c2e71f0))
* **YouTube Music - Discord Rich Presence:** Last online track is shown while playing local files (#6977) ([31fa3b853](https://github.com/0xAnasEzz/morphe-patches/commit/31fa3b853))

## [2.8.0-dev.3.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.3.fork.2) (2026-12-24)

### 🐛 Bug Fixes

* **Spoof video streams:** Videos take 12 seconds to load with the web clients when Google blocks the page for unusual traffic ([0009d17c3](https://github.com/0xAnasEzz/morphe-patches/commit/0009d17c3))
* **YouTube - Restore old video action bar:** Video title uses the old font with the classic layouts (#6979) ([f0c432f5c](https://github.com/0xAnasEzz/morphe-patches/commit/f0c432f5c))
* **YouTube - Morphe snackbar:** Snackbar stays at the height of the keyboard of a closed dialog ([fd1bf433b](https://github.com/0xAnasEzz/morphe-patches/commit/fd1bf433b))

## [2.8.0-dev.3.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.3.fork.1) (2026-12-23)

### ✨ New Features

* **YouTube - Liquid glass:** Add an option to draw the player and miniplayer buttons as liquid glass in place of the blur ([3747ba0de](https://github.com/0xAnasEzz/morphe-patches/commit/3747ba0de))
* **YouTube:** Add Liquid glass navigation bar, Shorts seekbar position, and Shorts custom liked heart (#6768) ([3b1fc40f1](https://github.com/0xAnasEzz/morphe-patches/commit/3b1fc40f1))

### 🐛 Bug Fixes

* **YouTube - Liquid glass:** Badges of the Shorts of channels are black ([53cbcf3ef](https://github.com/0xAnasEzz/morphe-patches/commit/53cbcf3ef))
* **YouTube - Feed view count, Return YouTube Dislike:** Shorts of channels do not show the badges with RenderNext ([66dc5880f](https://github.com/0xAnasEzz/morphe-patches/commit/66dc5880f))
* **YouTube - Liquid glass:** Fullscreen player buttons over the edge of the video are partly black ([47e0452e5](https://github.com/0xAnasEzz/morphe-patches/commit/47e0452e5))
* **YouTube - Liquid glass:** App crashes when a player or miniplayer button is pressed ([d0756fcd9](https://github.com/0xAnasEzz/morphe-patches/commit/d0756fcd9))
* **YouTube / YouTube Music - Casting:** Casting without ads fails if the Cast device is on another subnet (#6973) ([8e03d6e07](https://github.com/0xAnasEzz/morphe-patches/commit/8e03d6e07))
* **YouTube - Liquid glass:** Dark circles of the miniplayer buttons hide the glass ([83fb978ac](https://github.com/0xAnasEzz/morphe-patches/commit/83fb978ac))
* **YouTube - Return YouTube Dislike:** Like count is shown twice with RenderNext and the classic player layout ([343208faa](https://github.com/0xAnasEzz/morphe-patches/commit/343208faa))
* **YouTube:** Feed badges cover the title of Shorts if the title is shown on more lines ([aba378d86](https://github.com/0xAnasEzz/morphe-patches/commit/aba378d86))
* **YouTube - Feed view count:** Shorts of the Subscriptions tab and of channels do not show their view count ([82d826e84](https://github.com/0xAnasEzz/morphe-patches/commit/82d826e84))
* **YouTube - Keyword content filter:** Hidden videos with a localized or webp thumbnail are not counted in the statistics ([d6a2f64f8](https://github.com/0xAnasEzz/morphe-patches/commit/d6a2f64f8))
* **YouTube - DeArrow:** Localized thumbnails are not replaced ([fdc4fee7a](https://github.com/0xAnasEzz/morphe-patches/commit/fdc4fee7a))
* **YouTube:** "Force RenderNext" and the Save to playlist filters do not recognize the elements of a newer A/B test ([c98aacf7a](https://github.com/0xAnasEzz/morphe-patches/commit/c98aacf7a))
* **YouTube - Hide status bar:** Empty band above the navigation bar in Shorts and the feed for some accounts (#6712) ([bfe4866de](https://github.com/0xAnasEzz/morphe-patches/commit/bfe4866de))
* **YouTube - Interface ambient colors:** Top bar and status bar icons of some channels are white over the light glow ([0d9ec9c7f](https://github.com/0xAnasEzz/morphe-patches/commit/0d9ec9c7f))
* **YouTube - Glass player controls:** Buttons have no glass or only a part of it in fullscreen if the video is zoomed (#6968) ([a0ce48dd0](https://github.com/0xAnasEzz/morphe-patches/commit/a0ce48dd0))
* **YouTube - Restore original titles:** Titles stay translated in the RenderNext elements of a newer A/B test, and in Shorts that only the search finds (#6950) ([e9671614a](https://github.com/0xAnasEzz/morphe-patches/commit/e9671614a))
* **YouTube - Navigation bar:** "Hide Settings button on account page" does not hide the button (#6965) ([7abcf9dd5](https://github.com/0xAnasEzz/morphe-patches/commit/7abcf9dd5))
* **YouTube Music - Third-party lyrics:** Wait before requesting LRCLIB again after it rate limits the app (#6948) ([40067e57a](https://github.com/0xAnasEzz/morphe-patches/commit/40067e57a))
* **YouTube - Downloads:** Download button of a video offers only up to 1080p, also with "Force 4K download availability" (#6966) ([cef3381c9](https://github.com/0xAnasEzz/morphe-patches/commit/cef3381c9))
* **YouTube - Feed:** Video menus and badges use the wrong video or none for videos with a localized thumbnail ([a6970bdb4](https://github.com/0xAnasEzz/morphe-patches/commit/a6970bdb4))
* **YouTube - Hide layout components:** Feed flyout menu filter also hides the buttons of the toolbar, such as "Settings" and "Search" (#6965) ([ff402fb77](https://github.com/0xAnasEzz/morphe-patches/commit/ff402fb77))
* **YouTube - Glass thumbnail badges:** Glass does not cover the badge of music videos with a short duration (#6603) ([0767589ee](https://github.com/0xAnasEzz/morphe-patches/commit/0767589ee))
* **YouTube - Restore original titles:** Title of a Short that links to another video stays translated in the Shorts player (#6950) ([c601cf0df](https://github.com/0xAnasEzz/morphe-patches/commit/c601cf0df))
* **YouTube - Navigation bar:** Empty band between the Shorts player and the navigation bar if the room for the system navigation buttons is added twice (#6712) ([bd4a33094](https://github.com/0xAnasEzz/morphe-patches/commit/bd4a33094))
* **YouTube - Hide Shorts components:** "Hide header" does not hide the toolbar shown over the Shorts player (#6767) ([4d0f0b37a](https://github.com/0xAnasEzz/morphe-patches/commit/4d0f0b37a))
* **YouTube - Downloads:** Videos added to a saved playlist outside the app are not downloaded (#6923) ([390de2d82](https://github.com/0xAnasEzz/morphe-patches/commit/390de2d82))

## [2.8.0-dev.2.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.2.fork.1) (2026-12-23)

### ✨ New Features

* **YouTube - Hide video action buttons:** Add an option to hide the like count (#6955) ([6583b1b8d](https://github.com/0xAnasEzz/morphe-patches/commit/6583b1b8d))
* **YouTube - Glass player control buttons:** Add an option to hide the light edge (#6952) ([2b0f63e6c](https://github.com/0xAnasEzz/morphe-patches/commit/2b0f63e6c))
* **YouTube - Video bookmarks:** Delete all bookmarks of a video with a tap and hold (#6941) ([b797e5ce3](https://github.com/0xAnasEzz/morphe-patches/commit/b797e5ce3))
* **Reddit - Download location:** Add a {title} token for the title of the post (#6942) ([19dc73e4c](https://github.com/0xAnasEzz/morphe-patches/commit/19dc73e4c))
* **YouTube - Force animations:** Move the seekbar progress of the Shorts player continuously ([206bdae57](https://github.com/0xAnasEzz/morphe-patches/commit/206bdae57))
* **Reddit:** Add `Hide search bar logo` patch (#6935) ([28d71b1e6](https://github.com/0xAnasEzz/morphe-patches/commit/28d71b1e6))

### 🐛 Bug Fixes

* **YouTube - Restore original titles:** Titles of some shelves, of localized thumbnails, and of videos that failed to fetch stay translated (#6950) ([ba443e59e](https://github.com/0xAnasEzz/morphe-patches/commit/ba443e59e))
* **YouTube - Settings:** Long pressing a search result does not jump to the setting if the keyboard is open (#6957) ([69ef6302f](https://github.com/0xAnasEzz/morphe-patches/commit/69ef6302f))
* **YouTube - Restore original titles:** Feed cards show the translated title instead of the loading title, and it is not replaced if no request returns the same translation (#6950) ([7754e6873](https://github.com/0xAnasEzz/morphe-patches/commit/7754e6873))
* **YouTube - Hide layout components:** "Hide video labels" does not hide the "Hyped" label in playlists, channels and the watch history (#6792) ([0ff7c5d45](https://github.com/0xAnasEzz/morphe-patches/commit/0ff7c5d45))
* **YouTube - Interface ambient colors:** Pages opened with the Watch later, Downloads and History navigation buttons do not have the colors (#6953) ([0e0c78501](https://github.com/0xAnasEzz/morphe-patches/commit/0e0c78501))
* **YouTube - Theme:** Tabs bar of a channel page does not have the gradient colors of the page ([e68260afe](https://github.com/0xAnasEzz/morphe-patches/commit/e68260afe))
* **YouTube - Interface ambient colors:** Playlist header is hidden, so its white text and buttons are not readable with the light theme (#6824) ([3bc7e2edc](https://github.com/0xAnasEzz/morphe-patches/commit/3bc7e2edc))
* **YouTube - Navigation bar:** "Hide Chat button" does not hide the button in the Shorts player (#6936) ([a68a508c8](https://github.com/0xAnasEzz/morphe-patches/commit/a68a508c8))
* **YouTube - Navigation bar:** "Clear search when opened" does not clear the search opened from the search results (#6777) ([95b0f7abb](https://github.com/0xAnasEzz/morphe-patches/commit/95b0f7abb))
* **YouTube - Picture-in-picture button:** Playback controls are not shown if picture-in-picture is turned off in the YouTube settings (#6934) ([39b2ba110](https://github.com/0xAnasEzz/morphe-patches/commit/39b2ba110))
* **YouTube - Ambient mode:** "Shorts ambient mode" does not work with videos that are not as high as the screen (#6930) ([09a45e8b8](https://github.com/0xAnasEzz/morphe-patches/commit/09a45e8b8))
* **YouTube Music - Scrobbling:** Show one toast instead of an error on every like when Last.fm refuses to love tracks (#6938) ([68d8bbaff](https://github.com/0xAnasEzz/morphe-patches/commit/68d8bbaff))
* **YouTube / YouTube Music - Downloads:** Files exported to documents are named by the video id instead of the title (#6937) ([62cbee824](https://github.com/0xAnasEzz/morphe-patches/commit/62cbee824))
* **YouTube - Hide layout components:** "Hide video labels" does not hide the "Earns commission" label below the videos (#6933) ([ce0838023](https://github.com/0xAnasEzz/morphe-patches/commit/ce0838023))
* **YouTube - Hide Shorts components:** Join button, product stickers, info panels and paid promotion labels are not hidden with RenderNext (#6936) ([fb151977e](https://github.com/0xAnasEzz/morphe-patches/commit/fb151977e))
* **YouTube - Change start page:** The navigation button of the start page does nothing while Home is open, the first time the app is opened ([518efb79d](https://github.com/0xAnasEzz/morphe-patches/commit/518efb79d))
* **YouTube - Downloads:** Videos added to a downloaded playlist are never downloaded and stay on "Waiting to download" (#6923) ([7f6ef12ac](https://github.com/0xAnasEzz/morphe-patches/commit/7f6ef12ac))
* **YouTube - Disable auto feed refresh:** Comments of posts do not open after going back to Home (#6713) ([460d57ea2](https://github.com/0xAnasEzz/morphe-patches/commit/460d57ea2))
* **YouTube - Disable auto feed refresh:** The subscribed channels stay in the toolbar of the other tabs (#6424) ([6479932f8](https://github.com/0xAnasEzz/morphe-patches/commit/6479932f8))
* **YouTube - Hide layout components:** "Hide Posts menu" does not hide the Posts item in the More tab of Home ([58212c781](https://github.com/0xAnasEzz/morphe-patches/commit/58212c781))
* **YouTube - Downloads:** Videos added to a saved playlist are not downloaded when the playlist is downloaded again (#6563) ([9aa7d22ee](https://github.com/0xAnasEzz/morphe-patches/commit/9aa7d22ee))
* **YouTube - Theme:** Buttons, backgrounds and thumbnail seekbars keep the color of the app with RenderNext ([2c2aef228](https://github.com/0xAnasEzz/morphe-patches/commit/2c2aef228))
* **Theme:** Some icons, tabs and texts keep the color of the app with a custom text color ([d7f903209](https://github.com/0xAnasEzz/morphe-patches/commit/d7f903209))
* **YouTube - Shorts action buttons:** Download and clear screen buttons are missing in some Shorts, such as after swiping back to a Short (#6870) ([b225eda3a](https://github.com/0xAnasEzz/morphe-patches/commit/b225eda3a))
* **YouTube - Hide status bar:** Page headers show above the top bar on devices with a display cutout (#6766) ([aa38490d6](https://github.com/0xAnasEzz/morphe-patches/commit/aa38490d6))
* **YouTube - Theme:** Cast icon of the feed menu does not use the text color after a video was opened (#6914) ([489e0aab5](https://github.com/0xAnasEzz/morphe-patches/commit/489e0aab5))
* **YouTube - Shorts action buttons:** Buttons grow after liking a Short (#6909) ([6f07f1245](https://github.com/0xAnasEzz/morphe-patches/commit/6f07f1245))
* **YouTube - Hide layout components:** "Hide preview comment" does not hide the preview comment for some accounts (#6911) ([b441993c9](https://github.com/0xAnasEzz/morphe-patches/commit/b441993c9))
* **YouTube:** Hidden Shorts and videos leave empty cells in the grids, such as in the Subscriptions tab, with RenderNext (#6878) ([49ef8ab78](https://github.com/0xAnasEzz/morphe-patches/commit/49ef8ab78))
* **YouTube:** Playback time of a Short is unknown if a link to it starts the app ([320d645e7](https://github.com/0xAnasEzz/morphe-patches/commit/320d645e7))
* **YouTube - Hide layout components:** "Hide view count" does not hide the view count below the video title and in the description (#6833) ([65896ce0d](https://github.com/0xAnasEzz/morphe-patches/commit/65896ce0d))
* **YouTube Music - Third-party lyrics:** Do not log errors for lyrics layouts that YouTube Music does not send (#6940) ([2b66adbdb](https://github.com/0xAnasEzz/morphe-patches/commit/2b66adbdb))
* **YouTube Music - Third-party lyrics:** Find NetEase lyrics when the login is refused (#6943) ([2f801ac91](https://github.com/0xAnasEzz/morphe-patches/commit/2f801ac91))

## [2.8.0-dev.1.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.1.fork.3) (2026-12-23)

### ✨ New Features

* **Reddit - Customize post layout:** Add option to hide the menu button of posts in the feeds (#6900) ([9a6a3dd65](https://github.com/0xAnasEzz/morphe-patches/commit/9a6a3dd65))
* **YouTube - Captions:** Hide captions while dragging down in fullscreen (#6901) ([67d94955a](https://github.com/0xAnasEzz/morphe-patches/commit/67d94955a))

### 🐛 Bug Fixes

* **YouTube Music - Third-party lyrics:** mark instrumental and unavailable (#6931) ([561e00400](https://github.com/0xAnasEzz/morphe-patches/commit/561e00400))
* **YouTube Music - Crossfade:** Track picked on a watch fades over the seek duration (#6903) ([038678529](https://github.com/0xAnasEzz/morphe-patches/commit/038678529))
* **YouTube Music - Third-party lyrics:** Do not wait for the segments of skipped tracks (#6902) ([f095b99e7](https://github.com/0xAnasEzz/morphe-patches/commit/f095b99e7))
* Do not crash on Android 10 if a screen reader reads a sortable list ([72cb53666](https://github.com/0xAnasEzz/morphe-patches/commit/72cb53666))
* Show Jam failures that have no message ([d79404c3a](https://github.com/0xAnasEzz/morphe-patches/commit/d79404c3a))
* Hide both filter bars of the related videos ([51d2534ef](https://github.com/0xAnasEzz/morphe-patches/commit/51d2534ef))
* Keep the romanization of a TTML song after a line without one ([a4755323e](https://github.com/0xAnasEzz/morphe-patches/commit/a4755323e))
* Remove all formatting of bold and italic post text in the Reddit feed ([d8dae8d2f](https://github.com/0xAnasEzz/morphe-patches/commit/d8dae8d2f))
* Do not show binary PetitLyrics line timings as lyrics text ([256b3bcff](https://github.com/0xAnasEzz/morphe-patches/commit/256b3bcff))

## [2.8.0-dev.1.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.1.fork.2) (2026-12-22)

### ✨ New Features

* **YouTube - Navigation bar:** Add an option to move You to the toolbar (#6906) ([86a470b8b](https://github.com/0xAnasEzz/morphe-patches/commit/86a470b8b))
* **YouTube:** Add `Restore old YouTube font` patch (#6855) ([a51a655ce](https://github.com/0xAnasEzz/morphe-patches/commit/a51a655ce))

### 🐛 Bug Fixes

* **YouTube - Custom filter:** Components inside elements drawn with RenderNext are not hidden (#4367) ([1a39283c0](https://github.com/0xAnasEzz/morphe-patches/commit/1a39283c0))
* **YouTube - Hide Shorts components:** Sound label of trending sounds is not hidden ([b094f3122](https://github.com/0xAnasEzz/morphe-patches/commit/b094f3122))
* **YouTube - Navigation bar:** Last video of a playlist is under the glass navigation bar (#6766) ([d986b527b](https://github.com/0xAnasEzz/morphe-patches/commit/d986b527b))
* **YouTube Music - Crossfade:** Find shuffle buttons in one layout pass (#6858) ([2bbb8ae01](https://github.com/0xAnasEzz/morphe-patches/commit/2bbb8ae01))
* **YouTube Music - Open other music player links:** Add patch root availability declaration (#6872) ([f6fefe102](https://github.com/0xAnasEzz/morphe-patches/commit/f6fefe102))

## [2.8.0-dev.1.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.8.0-dev.1.fork.1) (2026-12-22)

### ✨ New Features

* **YouTube - Playlist improvements:** Add option to keep the position of the playlist panel when a video is tapped (#6822) ([868dc71dd](https://github.com/0xAnasEzz/morphe-patches/commit/868dc71dd))
* **YouTube - Disable double tap actions:** Add option to disable the double-tap seek pill ([203aaa688](https://github.com/0xAnasEzz/morphe-patches/commit/203aaa688))
* **YouTube - Ambient mode:** Add Watch page ambient colors (#6834) ([9ad976e05](https://github.com/0xAnasEzz/morphe-patches/commit/9ad976e05))
* **Reddit:** Add `Recently visited community limit` patch (#6808) ([079d94b7f](https://github.com/0xAnasEzz/morphe-patches/commit/079d94b7f))
* **YouTube - Hide layout components:** Show full video titles in feeds (#6807) ([2b6bb1358](https://github.com/0xAnasEzz/morphe-patches/commit/2b6bb1358))
* **Reddit:** Add `Hide pinned posts` patch (#6804) ([3c6979d76](https://github.com/0xAnasEzz/morphe-patches/commit/3c6979d76))
* **YouTube Music - Ask Music:** Add SoundFxEngine, Beat Blast, independent 8D spatial layer & AskMusic integration (#6697) ([b2e8b4f52](https://github.com/0xAnasEzz/morphe-patches/commit/b2e8b4f52))

### 🐛 Bug Fixes

* **YouTube - Force RenderNext:** Ask panel suggestions are sent when tapped (#6889) ([437bed65a](https://github.com/0xAnasEzz/morphe-patches/commit/437bed65a))
* **YouTube - Interface ambient colors:** Keep feed bars tinted on light gray pages (#6680) ([39c55daab](https://github.com/0xAnasEzz/morphe-patches/commit/39c55daab))
* **YouTube Music - Crossfade:** Equalizer apps show an error after quick skips and stop working after a pause (#6866) ([2edc701ed](https://github.com/0xAnasEzz/morphe-patches/commit/2edc701ed))
* **YouTube - Copy text:** Auto-translated video titles and Shorts titles are not copied with RenderNext ([e51c12e7a](https://github.com/0xAnasEzz/morphe-patches/commit/e51c12e7a))
* **YouTube - Copy text:** Tapping a Short drawn with RenderNext opens the "Select text" dialog or copies a comment (#6880) ([7dfb25164](https://github.com/0xAnasEzz/morphe-patches/commit/7dfb25164))
* **YouTube - Glass player controls:** Mute button of YouTube has no glass and ignores the background settings (#6882) ([90923045f](https://github.com/0xAnasEzz/morphe-patches/commit/90923045f))
* **YouTube - Player overlay buttons:** Chapter title is hidden or too short if YouTube shows its own mute button (#6869) ([0d7809cc1](https://github.com/0xAnasEzz/morphe-patches/commit/0d7809cc1))
* **YouTube - Keyword content filter:** Hidden Shorts leave empty cells in the grids of the Home and Subscriptions tabs with RenderNext ([13b475c3c](https://github.com/0xAnasEzz/morphe-patches/commit/13b475c3c))
* **YouTube:** Handle uncovered cases and exceptions of several patches ([ca749c0cf](https://github.com/0xAnasEzz/morphe-patches/commit/ca749c0cf))
* **YouTube - Interface ambient colors:** Error toast is shown if the page is sampled while the app opens or closes ([f988d08fc](https://github.com/0xAnasEzz/morphe-patches/commit/f988d08fc))
* **YouTube - Theme:** App crashes on startup if a drawable is created before the settings are available (#6877) ([c56ffbbd8](https://github.com/0xAnasEzz/morphe-patches/commit/c56ffbbd8))
* **YouTube - Miniplayer:** Minimal types have no title and buttons if the account uses the second miniplayer controller (#6873) ([ea42492f1](https://github.com/0xAnasEzz/morphe-patches/commit/ea42492f1))
* **YouTube - Shorts action buttons:** Download and clear screen buttons are missing if the action buttons are drawn with RenderNext (#6870) ([568331676](https://github.com/0xAnasEzz/morphe-patches/commit/568331676))
* **YouTube - Hide Shorts components:** Hide the components of the Shorts overlay drawn with RenderNext instead of turning RenderNext off ([6f31a167f](https://github.com/0xAnasEzz/morphe-patches/commit/6f31a167f))
* **YouTube - Hide Shorts components:** Buttons and labels are not hidden if the account draws the Shorts overlay with RenderNext ([826247027](https://github.com/0xAnasEzz/morphe-patches/commit/826247027))
* **YouTube - Glass player controls:** Glass looks different each time the controls show on HyperOS (#6850) ([b36e43656](https://github.com/0xAnasEzz/morphe-patches/commit/b36e43656))
* **YouTube / YouTube Music - Spoof video streams:** playerJs not found if the network blocks www.youtube.com (#6865) ([8e82b99fa](https://github.com/0xAnasEzz/morphe-patches/commit/8e82b99fa))
* **YouTube - Shorts action buttons:** Action buttons overlap the like and comment counts if the labels are hidden (#6620) ([87d79e404](https://github.com/0xAnasEzz/morphe-patches/commit/87d79e404))
* **YouTube:** Double-tap seek pill moves ahead of the smooth seekbar ([1b5c27cd5](https://github.com/0xAnasEzz/morphe-patches/commit/1b5c27cd5))
* **YouTube - Downloads:** Playlist download shows the Premium upsell or only some qualities (#6563) ([02a50c8a9](https://github.com/0xAnasEzz/morphe-patches/commit/02a50c8a9))
* **YouTube - Feed view count:** View count is not shown in landscape if the screen has insets at its sides (#6820) ([7a7ad753b](https://github.com/0xAnasEzz/morphe-patches/commit/7a7ad753b))
* **YouTube - Hide layout components:** Feed flyout menu filter does not hide the shuffle and report items of the playlist menu (#6802) ([befed48f9](https://github.com/0xAnasEzz/morphe-patches/commit/befed48f9))
* **YouTube - Theme:** Status bar icons are black over the player after a Short is opened with the light theme (#6852) ([d3fa1bca9](https://github.com/0xAnasEzz/morphe-patches/commit/d3fa1bca9))
* **YouTube / YouTube Music:** Morphe settings are empty if a translation has an invalid format (#6853) ([6afaebe69](https://github.com/0xAnasEzz/morphe-patches/commit/6afaebe69))
* **YouTube Music - Third-party lyrics:** VideoId state, lrc enhancement, download lyrics tag intergration (#6790) ([129d91fb4](https://github.com/0xAnasEzz/morphe-patches/commit/129d91fb4))
* Merge `Force RenderNext` into `Debugging` patch ([522570805](https://github.com/0xAnasEzz/morphe-patches/commit/522570805))

## [2.7.0-dev.15.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.15.fork.1) (2026-12-22)

### ✨ New Features

* **YouTube - Feed card layout:** Restore additional feed card styles (#6849) ([591bcfc60](https://github.com/0xAnasEzz/morphe-patches/commit/591bcfc60))
* **YouTube - Hide layout components:** Restore "Hide preview comment" of the video player with a better way to filter it, with both Litho and RenderNext (#6840) ([0fba14425](https://github.com/0xAnasEzz/morphe-patches/commit/0fba14425))
* **YouTube - Video action bar:** Show the full video title on as many lines as it needs ([c444f51c8](https://github.com/0xAnasEzz/morphe-patches/commit/c444f51c8))
* **Spoof video streams:** Use the current versions of Edge, WebView and the website for the web clients ([0b41c3841](https://github.com/0xAnasEzz/morphe-patches/commit/0b41c3841))
* **YouTube - Loop video:** Loop from the start of the video if the start of the range is empty ([7ad8b33c9](https://github.com/0xAnasEzz/morphe-patches/commit/7ad8b33c9))

### 🐛 Bug Fixes

* **YouTube - Return YouTube Dislike:** Dislikes are too near to the end of the button with RenderNext and classic player layout ([3875d0b5c](https://github.com/0xAnasEzz/morphe-patches/commit/3875d0b5c))
* **YouTube - Force RenderNext:** Draw playlist rows with Litho only if a drag handle option of "Playlist improvements" is on (#6848) ([bb12befd7](https://github.com/0xAnasEzz/morphe-patches/commit/bb12befd7))
* **YouTube - Disable layout updates:** "More videos" overlay of fullscreen is broken when layout updates are not disabled (#6797) (#6847) ([126541955](https://github.com/0xAnasEzz/morphe-patches/commit/126541955))
* **YouTube - Hide player flyout menu components:** "Hide On-the-go menu" does not hide the item of accounts with Premium (#6839) (#6846) ([eca1c8f08](https://github.com/0xAnasEzz/morphe-patches/commit/eca1c8f08))
* **YouTube - Hide layout components:** "Hide view count" does not hide the view counts of the watch history and the playlist panel of the player (#6833) (#6845) ([5a4baa377](https://github.com/0xAnasEzz/morphe-patches/commit/5a4baa377))
* **YouTube:** Keep Downloads selected when opened from the navigation bar (#6827) ([d15ace920](https://github.com/0xAnasEzz/morphe-patches/commit/d15ace920))
* **YouTube - Return YouTube Dislike:** Show the dislikes after the dislike icon with RenderNext and classic player layout (#6841) ([0bc8bebe5](https://github.com/0xAnasEzz/morphe-patches/commit/0bc8bebe5))
* **YouTube - Force RenderNext:** Apply the RenderNext fixes also if YouTube uses RenderNext without forcing it ([73dfde7d2](https://github.com/0xAnasEzz/morphe-patches/commit/73dfde7d2))
* **YouTube - Feed badges:** Do less work while scrolling the feed (#6836) ([2e87e9050](https://github.com/0xAnasEzz/morphe-patches/commit/2e87e9050))
* **YouTube - Restore original titles:** The description shows another title than the watch page if the title is not verified yet ([04b25380e](https://github.com/0xAnasEzz/morphe-patches/commit/04b25380e))
* **YouTube - Ambient mode:** The current video of the playlist panel does not show the light of the player ([b6eb02d1c](https://github.com/0xAnasEzz/morphe-patches/commit/b6eb02d1c))
* **YouTube - SponsorBlock:** Skip buttons are not aligned with the timestamp in fullscreen ([ea95f59a4](https://github.com/0xAnasEzz/morphe-patches/commit/ea95f59a4))
* **YouTube - Morphe snackbar:** Snackbar can be shown at the height of the closed keyboard ([c325c50eb](https://github.com/0xAnasEzz/morphe-patches/commit/c325c50eb))
* **YouTube - Force RenderNext:** Require YouTube 21.51 or newer ([5302e5a25](https://github.com/0xAnasEzz/morphe-patches/commit/5302e5a25))

## [2.7.0-dev.12.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.12.fork.2) (2026-12-22)

### ✨ New Features

* **YouTube - Force animations:** Animate the cursor of the search bar ([1d456c140](https://github.com/0xAnasEzz/morphe-patches/commit/1d456c140))

### 🐛 Bug Fixes

* **YouTube - Force RenderNext:** View count and like count badges are not shown on playlists and channel video lists ([f9f878c52](https://github.com/0xAnasEzz/morphe-patches/commit/f9f878c52))
* **YouTube - Force RenderNext:** App crashes when the notifications show a like notification ([a5feb5d1a](https://github.com/0xAnasEzz/morphe-patches/commit/a5feb5d1a))
* **YouTube - Force RenderNext:** RenderNext flags of the Shorts overlay were always turned off ([6a4577059](https://github.com/0xAnasEzz/morphe-patches/commit/6a4577059))

## [2.7.0-dev.12.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.12.fork.1) (2026-12-21)

### ✨ New Features

* **YouTube - DeArrow:** Add setting to pick if DeArrow toggle icon is shown for titles, thumbnails, or both ([2bcde1ccf](https://github.com/0xAnasEzz/morphe-patches/commit/2bcde1ccf))
* **YouTube Music - Theme:** Add a light theme, text and accent colors (#6665) ([5c40e0bdf](https://github.com/0xAnasEzz/morphe-patches/commit/5c40e0bdf))
* **YouTube - Navigation bar:** Add Downloads and History buttons (#6538) ([a1fe6d476](https://github.com/0xAnasEzz/morphe-patches/commit/a1fe6d476))

### 🐛 Bug Fixes

* **YouTube Music - Save start time:** Add colons while typing the time ([7285fc691](https://github.com/0xAnasEzz/morphe-patches/commit/7285fc691))
* **YouTube Music - Animated artwork:** Keep video colors in the light theme ([bd6da9282](https://github.com/0xAnasEzz/morphe-patches/commit/bd6da9282))
* **YouTube - Discord Rich Presence:** Keep Discord notifications arriving while logged in (#6814) ([56d8b94d2](https://github.com/0xAnasEzz/morphe-patches/commit/56d8b94d2))
* **YouTube - Ghost mode:** Start videos at the default playback speed ([c1f244e7c](https://github.com/0xAnasEzz/morphe-patches/commit/c1f244e7c))
* **Settings assistant:** Show settings matching AI hints if Gemini Nano fails ([b53d918a5](https://github.com/0xAnasEzz/morphe-patches/commit/b53d918a5))
* **Settings assistant:** Find settings by words of their AI hints ([698efd6d2](https://github.com/0xAnasEzz/morphe-patches/commit/698efd6d2))
* **YouTube - Shorts action buttons:** Turn off the view count by default ([bb0d2dd48](https://github.com/0xAnasEzz/morphe-patches/commit/bb0d2dd48))
* **YouTube - Navigation bar:** Improve selected button icons ([15093ed53](https://github.com/0xAnasEzz/morphe-patches/commit/15093ed53))
* **YouTube - Client side queue:** Start the next queued video in the background (#6779) ([30ee778c8](https://github.com/0xAnasEzz/morphe-patches/commit/30ee778c8))

## [2.7.0-dev.10.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.10.fork.3) (2026-12-21)

### ✨ New Features

* **Reddit:** Add `Navigation icon size` patch (#6773) ([d2c32a754](https://github.com/0xAnasEzz/morphe-patches/commit/d2c32a754))
* **Reddit:** Reorganise the Morphe settings pages (#6772) ([9a952c632](https://github.com/0xAnasEzz/morphe-patches/commit/9a952c632))
* **YouTube - Captions:** Allow overriding publisher styles (#6741) ([cc63a865a](https://github.com/0xAnasEzz/morphe-patches/commit/cc63a865a))
* **YouTube Music:** Add "Gemini support for Android Auto" patch (#6601) ([225fa9168](https://github.com/0xAnasEzz/morphe-patches/commit/225fa9168))

### 🐛 Bug Fixes

* **YouTube - Client-side queue:** Restore replay behavior (#6775) ([3cd7ae689](https://github.com/0xAnasEzz/morphe-patches/commit/3cd7ae689))
* **YouTube Music - Android Auto:** Premium screen on player after Bluetooth connection (#6801) ([404931f10](https://github.com/0xAnasEzz/morphe-patches/commit/404931f10))
* **YouTube - Hide Shorts components:** Prevent OutOfMemoryError when filtering Shorts (#6782) ([9d061bbfa](https://github.com/0xAnasEzz/morphe-patches/commit/9d061bbfa))
* **YouTube - Ghost mode:** Restore Save to playlist on watch pages and menus (#6763) ([a91e2579c](https://github.com/0xAnasEzz/morphe-patches/commit/a91e2579c))
* **YouTube - Fix page padding:** Restore cold-start feed offset and Search exit animation (#6739) ([f124305f9](https://github.com/0xAnasEzz/morphe-patches/commit/f124305f9))
* **YouTube - Captions:** Preserve shadow and outline effects on progressive captions (#6734) ([0f285d539](https://github.com/0xAnasEzz/morphe-patches/commit/0f285d539))

## [2.7.0-dev.10.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.10.fork.2) (2026-12-20)

### 🐛 Bug Fixes

* **YouTube - Force RenderNext:** Show and hide comment replies (#6795) ([179a5a2b4](https://github.com/0xAnasEzz/morphe-patches/commit/179a5a2b4))

## [2.7.0-dev.10.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.10.fork.1) (2026-12-20)

### 🐛 Bug Fixes

* **YouTube Music - Crossfade:** Fix track change failing on 9.51 ([8fc44643a](https://github.com/0xAnasEzz/morphe-patches/commit/8fc44643a))

## [2.7.0-dev.9.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.9.fork.1) (2026-12-20)

### ✨ New Features

* **Reddit:** Add `Change start page` patch (#6744) ([be01bee83](https://github.com/0xAnasEzz/morphe-patches/commit/be01bee83))
* **YouTube - Spoof video streams:** Expose TV_DASH as a selectable spoof streaming client (#6764) ([4f5980a44](https://github.com/0xAnasEzz/morphe-patches/commit/4f5980a44))
* **YouTube Music - Third-party lyrics:** Auto-fetch lyrics on download and separate from cache (#6700) ([464933933](https://github.com/0xAnasEzz/morphe-patches/commit/464933933))
* **YouTube Music - Navigation bar:** Add `Restore Samples tab` option (#6755) ([7005a2f4b](https://github.com/0xAnasEzz/morphe-patches/commit/7005a2f4b))
* **YouTube - Replay slower button:** Allow hiding the button without disabling swipe to replay (#6738) ([889a0e085](https://github.com/0xAnasEzz/morphe-patches/commit/889a0e085))

### 🐛 Bug Fixes

* **YouTube Music - Manual song replacement:** Prevent crash when opening Liked Music (#6771) ([fb1af9ab7](https://github.com/0xAnasEzz/morphe-patches/commit/fb1af9ab7))
* **YouTube - Spoof video stream:** Retry visible stale website session page (#6740) ([19d5fde79](https://github.com/0xAnasEzz/morphe-patches/commit/19d5fde79))
* **YouTube - Channel search:** Avoid UI freeze on large sorted results (#6747) ([1597fecfb](https://github.com/0xAnasEzz/morphe-patches/commit/1597fecfb))
* **YouTube Music - Player view count:** Keep the count in place and show it in right to left layouts (#6733) ([af8f937b5](https://github.com/0xAnasEzz/morphe-patches/commit/af8f937b5))

### 🚀 Updated App Support

* **YouTube Music:** Add experimental support for `9.51.51` ([33220c42d](https://github.com/0xAnasEzz/morphe-patches/commit/33220c42d))

## [2.7.0-dev.8.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.8.fork.3) (2026-12-20)

### ✨ New Features

* **YouTube - Hide layout components:** Remove the deprecated "Hide preview comment" setting of the video player ([74e534099](https://github.com/0xAnasEzz/morphe-patches/commit/74e534099))

### 🐛 Bug Fixes

* **YouTube - Fullscreen playlist panel:** Playlists do not open on tablets (#6748) ([ddaeed4cf](https://github.com/0xAnasEzz/morphe-patches/commit/ddaeed4cf))

## [2.7.0-dev.8.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.8.fork.2) (2026-12-19)

### ✨ New Features

* **YouTube - Captions:** Allow disabling the patch or using the Android caption style (#6678) ([1ff54a52c](https://github.com/0xAnasEzz/morphe-patches/commit/1ff54a52c))

### 🐛 Bug Fixes

* **YouTube - Force RenderNext:** Drag to reorder Watch later videos (#6732) ([6dd473af2](https://github.com/0xAnasEzz/morphe-patches/commit/6dd473af2))

## [2.7.0-dev.8.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.8.fork.1) (2026-12-19)

### ✨ New Features

* **Reddit - Theme:** Add a color editor with a live preview and theme cards (#6649) ([d1bf5f68f](https://github.com/0xAnasEzz/morphe-patches/commit/d1bf5f68f))
* **YouTube Music:** Add toggle to hide No connection bar offline (#6696) ([d1cabe909](https://github.com/0xAnasEzz/morphe-patches/commit/d1cabe909))

### 🐛 Bug Fixes

* **Reddit:** Add experimental support for `2026.51.0` (#6721) ([626bb58c7](https://github.com/0xAnasEzz/morphe-patches/commit/626bb58c7))
* solved CI compilation error ([a0875668b](https://github.com/0xAnasEzz/morphe-patches/commit/a0875668b))
* **Spoof video stream:** Only decompress SABR bodies of rewritten clients (#6670) ([a17f8b5eb](https://github.com/0xAnasEzz/morphe-patches/commit/a17f8b5eb))
* **YouTube - Interface ambient colors:** The status bar is transparent while a playlist slides in ([c6860daa5](https://github.com/0xAnasEzz/morphe-patches/commit/c6860daa5))
* **YouTube - Force RenderNext:** Return YouTube Dislike was not showing the dislikes of the player, the glass duration badge did not move with a swiped video, the preview comment was not hidden, and the description had a dark band above 'Show more' ([9373ccb25](https://github.com/0xAnasEzz/morphe-patches/commit/9373ccb25))
* **Clone app:** Clone Google Photos providers (#6699) ([4ffc9e199](https://github.com/0xAnasEzz/morphe-patches/commit/4ffc9e199))

## [2.7.0-dev.7.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.7.fork.1) (2026-12-19)

### ✨ New Features

* **YouTube Music - Change miniplayer color:** Add custom miniplayer background color (#6643) ([177004351](https://github.com/0xAnasEzz/morphe-patches/commit/177004351))
* **YouTube - Hide Shorts components:** Add option to hide Shorts header (#6663) ([1a428e563](https://github.com/0xAnasEzz/morphe-patches/commit/1a428e563))
* **YouTube Music - Hide layout components:** Add options to hide Liked music and Episodes for later (#6655) ([cf378432b](https://github.com/0xAnasEzz/morphe-patches/commit/cf378432b))
* **YouTube - Navigation bar:** Add option to hide the account page Settings button (#6660) ([ef37a6e6f](https://github.com/0xAnasEzz/morphe-patches/commit/ef37a6e6f))
* **YouTube Music - Hide layout components:** Add option to hide the floating Play button (#6656) ([0f82b3267](https://github.com/0xAnasEzz/morphe-patches/commit/0f82b3267))
* **YouTube Music - Hide layout components:** Add option to hide artists in the Library (#6654) ([144c25a2c](https://github.com/0xAnasEzz/morphe-patches/commit/144c25a2c))
* **YouTube Music - Third-party lyrics:** Add option to hide artist name with live lyrics (#6650) ([f0d0a8c6b](https://github.com/0xAnasEzz/morphe-patches/commit/f0d0a8c6b))
* **YouTube - Navigation bar:** Add option to clear search when opened (#2590) (#6662) ([dc3fa77dc](https://github.com/0xAnasEzz/morphe-patches/commit/dc3fa77dc))

### 🐛 Bug Fixes

* **Reddit - Hide media viewer components:** Prevent feed flicker when closing the media viewer (#6693) ([8c230691f](https://github.com/0xAnasEzz/morphe-patches/commit/8c230691f))
* **YouTube - Captions:** Map generic zh captions to Simplified Chinese (#6690) ([b6503169d](https://github.com/0xAnasEzz/morphe-patches/commit/b6503169d))
* **Spoof video streams:** Remove experimental visionOS clients that no longer work reliably ([653aa6af3](https://github.com/0xAnasEzz/morphe-patches/commit/653aa6af3))
* **YouTube - Hide layout components:** Hide buttons of search channel card with RenderNext (#6695) ([b026e77dd](https://github.com/0xAnasEzz/morphe-patches/commit/b026e77dd))
* **YouTube:** Keep feed badges on inline card after Shorts (#6686) ([d8283bb60](https://github.com/0xAnasEzz/morphe-patches/commit/d8283bb60))
* **YouTube Music - Animated artwork:** Keep playing while the music is paused (#6653) ([fd434f2e5](https://github.com/0xAnasEzz/morphe-patches/commit/fd434f2e5))
* **YouTube Music - Animated artwork:** Hide double tap overlay over Canvas (#6652) ([0e850bf65](https://github.com/0xAnasEzz/morphe-patches/commit/0e850bf65))
* **YouTube Music - Navigation bar:** Honor width setting when merged with the miniplayer (#5958) (#6647) ([18b73bfc0](https://github.com/0xAnasEzz/morphe-patches/commit/18b73bfc0))

## [2.7.0-dev.6.fork.5](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.6.fork.5) (2026-12-19)

### ✨ New Features

* **YouTube - Settings:** Include app and patch versions in exported settings filename (#6658) ([79b581bcb](https://github.com/0xAnasEzz/morphe-patches/commit/79b581bcb))
* **YouTube Music - Discord Rich Presence:** Add custom activity name (#6646) ([efde080b4](https://github.com/0xAnasEzz/morphe-patches/commit/efde080b4))
* **YouTube:** Add Force RenderNext (#6685) ([918174d26](https://github.com/0xAnasEzz/morphe-patches/commit/918174d26))

### 🐛 Bug Fixes

* **YouTube - Force RenderNext:** Player flyout, thumbnail badges and titles replacement was not working ([08f126b42](https://github.com/0xAnasEzz/morphe-patches/commit/08f126b42))
* **YouTube - Interface ambient colors:** The messages page glows with the colors of the feed ([6b2513a8e](https://github.com/0xAnasEzz/morphe-patches/commit/6b2513a8e))

## [2.7.0-dev.6.fork.4](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.6.fork.4) (2026-12-19)

### 🐛 Bug Fixes

* **YouTube - Feed view count / Return YouTube Dislike:** Badges draw the card again whenever it is laid out ([4871927ef](https://github.com/0xAnasEzz/morphe-patches/commit/4871927ef))
* **YouTube - Glass thumbnail badges:** Thumbnails are blurred again whenever a card is drawn again ([a391b1ca9](https://github.com/0xAnasEzz/morphe-patches/commit/a391b1ca9))
* **Settings assistant:** Indexing the settings after an update makes the app lag ([45910e82d](https://github.com/0xAnasEzz/morphe-patches/commit/45910e82d))

## [2.7.0-dev.6.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.6.fork.3) (2026-12-18)

### 🐛 Bug Fixes

* **YouTube - Playback speed:** Player settings menu does not show the playback speed when it is not one of the custom playback speeds ([c55c7a269](https://github.com/0xAnasEzz/morphe-patches/commit/c55c7a269))
* **YouTube - Navigation bar:** Account switcher shortcut opens the account switcher of a signed in account instead of the incognito sheet in incognito mode ([284acbce3](https://github.com/0xAnasEzz/morphe-patches/commit/284acbce3))
* **Spoof video streams:** Web clients stop working for the session after the system kills the JavaScript sandbox ([18062c957](https://github.com/0xAnasEzz/morphe-patches/commit/18062c957))
* **YouTube:** Android 8.0/9.0 dark mode does not work if the app is restarted before enabling dark mode ([c7757802e](https://github.com/0xAnasEzz/morphe-patches/commit/c7757802e))

## [2.7.0-dev.6.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.6.fork.2) (2026-12-18)

### ✨ New Features

* **YouTube - Channel whitelist:** Apply 1x speed immediately after whitelisting the playing channel (#5019) (#6661) ([6e71dc332](https://github.com/0xAnasEzz/morphe-patches/commit/6e71dc332))
* **YouTube Music:** Add Save start time patch (#6642) ([253463366](https://github.com/0xAnasEzz/morphe-patches/commit/253463366))
* **YouTube - Captions:** Set automatic captions separately for videos and Shorts (#6606) ([5cb2ec4d5](https://github.com/0xAnasEzz/morphe-patches/commit/5cb2ec4d5))
* **YouTube - Hide layout components:** Add options to hide course, playlist and podcast cards (#6581) ([8a76840df](https://github.com/0xAnasEzz/morphe-patches/commit/8a76840df))
* **YouTube - Miniplayer:** Offer the Modern 3 type again on 21.29+ (#5997) ([38558a102](https://github.com/0xAnasEzz/morphe-patches/commit/38558a102))

### 🐛 Bug Fixes

* **YouTube / YouTube Music - Change header:** Use one custom header size that matches the built in logo ([6ccfa434c](https://github.com/0xAnasEzz/morphe-patches/commit/6ccfa434c))
* **YouTube Music:** Add Sharp album art corners patch (#6651) ([637c0a358](https://github.com/0xAnasEzz/morphe-patches/commit/637c0a358))
* **YouTube - Client/Premium-style queue:** Fix the first video added to the queue from History page (#6668) ([75551c035](https://github.com/0xAnasEzz/morphe-patches/commit/75551c035))
* **YouTube Music:** Show local tracks in Discord Rich Presence (#6644) ([9070e078e](https://github.com/0xAnasEzz/morphe-patches/commit/9070e078e))
* **YouTube Music - Animated artwork:** Re-find the player views after returning from the background (#6387) (#6645) ([4ec31d030](https://github.com/0xAnasEzz/morphe-patches/commit/4ec31d030))
* **YouTube Music - Custom branding:** Replace the new header logo too (#6634) ([2a9903365](https://github.com/0xAnasEzz/morphe-patches/commit/2a9903365))
* **Reddit - Rounded post cards:** Keep pure black cards black in the AMOLED theme (#6451) (#6632) ([72a8098f6](https://github.com/0xAnasEzz/morphe-patches/commit/72a8098f6))
* **Reddit - Swipe posts:** Hide and Mark as viewed open the post menu on recommended posts (#6638) ([3ceb95796](https://github.com/0xAnasEzz/morphe-patches/commit/3ceb95796))
* **YouTube Music - Third-party lyrics:** Fix glyph squishing, romaji spacing, and HTML entities (#6593) ([22976cf77](https://github.com/0xAnasEzz/morphe-patches/commit/22976cf77))

## [2.7.0-dev.6.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.6.fork.1) (2026-12-18)

### ✨ New Features

* **YouTube Music:** Manual Song Replacement with persistent Audio/Video switching (#6279) ([644bdef11](https://github.com/0xAnasEzz/morphe-patches/commit/644bdef11))
* **YouTube Music - Miniplayer:** Add option to use normal miniplayer in lyrics and comments (#4785) (#6630) ([88ff5dae4](https://github.com/0xAnasEzz/morphe-patches/commit/88ff5dae4))
* **YouTube - Casting:** Add an option to disable the automatic TV connection (#6619) ([19ec16704](https://github.com/0xAnasEzz/morphe-patches/commit/19ec16704))
* **YouTube / YouTube Music - Custom branding:** Show the header logos in place of their names ([2cddfe72c](https://github.com/0xAnasEzz/morphe-patches/commit/2cddfe72c))
* **YouTube / YouTube Music - SponsorBlock:** Show the segment behavior in the text color ([51ca89142](https://github.com/0xAnasEzz/morphe-patches/commit/51ca89142))

### 🐛 Bug Fixes

* **YouTube - Comment search:** Show replies of searched comments by their replied comment id (#6574) (#6636) ([f156e6106](https://github.com/0xAnasEzz/morphe-patches/commit/f156e6106))
* **YouTube - Continue watching on startup:** Hide the restored miniplayer label while the startup animation view is visible (#6298) (#6637) ([9c80c01de](https://github.com/0xAnasEzz/morphe-patches/commit/9c80c01de))
* **YouTube - Feed card layout:** Collaboration videos have no avatar and live avatars have no live ring in the classic layout ([38bbddf09](https://github.com/0xAnasEzz/morphe-patches/commit/38bbddf09))
* **YouTube:** Reset white toolbar settings icon after leaving Shorts (#6576) (#6648) ([debbc3828](https://github.com/0xAnasEzz/morphe-patches/commit/debbc3828))
* **YouTube:** Show feed badges right after a refresh and on the Shorts of the search results ([82cc7cf2b](https://github.com/0xAnasEzz/morphe-patches/commit/82cc7cf2b))
* **YouTube - Downloads:** Include 4K/1440p formats in playlist Download button offlineability (#6563) (#6635) ([28d332b9c](https://github.com/0xAnasEzz/morphe-patches/commit/28d332b9c))
* **YouTube:** Navigation bar buttons do not respond in a scaled floating window (#6609) ([d8fb907cf](https://github.com/0xAnasEzz/morphe-patches/commit/d8fb907cf))
* **YouTube Music - Hide ads:** Hide the Smart Downloads promo banner in Your downloads (#6526) (#6629) ([c5219bf56](https://github.com/0xAnasEzz/morphe-patches/commit/c5219bf56))
* **YouTube:** Keep thumbnail badges and action bar icon color after Shorts (#6576) (#6628) ([23b099623](https://github.com/0xAnasEzz/morphe-patches/commit/23b099623))
* **YouTube - Glass thumbnail badges:** Cover the dark background of duration badges drawn by another view (#6603) ([afc5c392f](https://github.com/0xAnasEzz/morphe-patches/commit/afc5c392f))
* **YouTube - Hide layout components:** Sanitize watch page video subtitle with RenderNext (#6622) ([ec77e58d8](https://github.com/0xAnasEzz/morphe-patches/commit/ec77e58d8))
* **YouTube - Disable auto feed refresh:** Back button of the search does not work after the app comes back from the background (#6604) ([77ba8541c](https://github.com/0xAnasEzz/morphe-patches/commit/77ba8541c))
* **YouTube - Feed video actions:** Keep the thumbnail buttons of the card that plays in the feed (#6576) ([67f37f17e](https://github.com/0xAnasEzz/morphe-patches/commit/67f37f17e))
* **YouTube / YouTube Music - Glass menus:** Menus are transparent without blur on Samsung devices in the power saving mode ([990d31782](https://github.com/0xAnasEzz/morphe-patches/commit/990d31782))
* **YouTube - Continue watching on startup:** Hide the restored miniplayer label while the startup animation view is visible (#6298) ([814a7e6ad](https://github.com/0xAnasEzz/morphe-patches/commit/814a7e6ad))
* **YouTube - Comment search:** Show replies of searched comments by their replied comment id (#6574) ([9665c9297](https://github.com/0xAnasEzz/morphe-patches/commit/9665c9297))
* **YouTube - Downloads:** Unlock playlist qualities when the save call is an interface method (#6563) ([3ca57fd15](https://github.com/0xAnasEzz/morphe-patches/commit/3ca57fd15))
* **YouTube Music:** Respect merged nav bar spacing and restore glass menu blur after resume (#5958) (#6616) ([63f68af26](https://github.com/0xAnasEzz/morphe-patches/commit/63f68af26))
* **YouTube - Hide layout components:** Disable menu filters that found no items yet ([9e53718c5](https://github.com/0xAnasEzz/morphe-patches/commit/9e53718c5))
* **YouTube - Disable video codecs:** Use VP9 by default only if the device has a hardware VP9 decoder ([6ac85fa71](https://github.com/0xAnasEzz/morphe-patches/commit/6ac85fa71))
* **YouTube - Downloads:** Do not save visionOS streams ([373d61e84](https://github.com/0xAnasEzz/morphe-patches/commit/373d61e84))

## [2.7.0-dev.5.fork.5](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.5.fork.5) (2026-12-18)

### ✨ New Features

* **YouTube:** Add `Keyboard shortcuts` patch (#5993) ([c8bc4ee89](https://github.com/0xAnasEzz/morphe-patches/commit/c8bc4ee89))
* **YouTube - Captions:** Add in-video transcript search (#6567) ([cfc7fb777](https://github.com/0xAnasEzz/morphe-patches/commit/cfc7fb777))
* **Reddit:** Add `Swipe posts` patch (#6570) ([3c90d7eca](https://github.com/0xAnasEzz/morphe-patches/commit/3c90d7eca))

### 🐛 Bug Fixes

* **YouTube Music - Casting:** Keep phone tracks slightly unmuted while casting (#5611) (#6607) ([7c21ab1a2](https://github.com/0xAnasEzz/morphe-patches/commit/7c21ab1a2))
* **YouTube:** App freezes and can show an ANR when data loads on a slow connection, a file loads from a slow document provider or a video frame is copied on Android 12 and 13 ([138ad5412](https://github.com/0xAnasEzz/morphe-patches/commit/138ad5412))

## [2.7.0-dev.5.fork.4](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.5.fork.4) (2026-12-18)

### 🐛 Bug Fixes

* **YouTube - Ask flyout menu:** Keyboard closes or covers the text field on tablets, such as with a hidden taskbar ([dc8091c1b](https://github.com/0xAnasEzz/morphe-patches/commit/dc8091c1b))
* **YouTube - Navigation bar:** Back arrow of the search does nothing when the search is opened from the navigation bar with the toolbar search button hidden ([c9c5b5d34](https://github.com/0xAnasEzz/morphe-patches/commit/c9c5b5d34))
* **YouTube:** Fix the playlist hook of Downloads (#6563), the startup animation state before 21.30, and the Glass menus blur recreated on first focus ([4e3dd7fb8](https://github.com/0xAnasEzz/morphe-patches/commit/4e3dd7fb8))
* **YouTube - Ghost mode:** Restore Shorts buttons when the overlay has no visibility key (#6605) ([229f81eb3](https://github.com/0xAnasEzz/morphe-patches/commit/229f81eb3))
* **YouTube - Interface ambient colors:** Show the glow behind black bars of channel pages with a dark theme color (#6210) ([02d242057](https://github.com/0xAnasEzz/morphe-patches/commit/02d242057))
* **YouTube / YouTube Music - Glass menus:** Fill the panel behind injected menu items with glass (#6416) ([dc475bfe5](https://github.com/0xAnasEzz/morphe-patches/commit/dc475bfe5))
* **YouTube - Ghost mode:** Like and Save Shorts on older layouts with the shorts action bar template (#6350) ([45d9a1a87](https://github.com/0xAnasEzz/morphe-patches/commit/45d9a1a87))
* **YouTube - Ghost mode:** Toolbar toggle keeps the white icon color of Shorts (#6576) ([c926f0924](https://github.com/0xAnasEzz/morphe-patches/commit/c926f0924))
* **YouTube / YouTube Music - Glass menus:** Restore blur when the window regains focus after resume (#5958) ([048e90c78](https://github.com/0xAnasEzz/morphe-patches/commit/048e90c78))
* **YouTube - Downloads:** Offer the 4K playlist qualities with "Ask each time" quality (#6563) ([1ac8aa9e8](https://github.com/0xAnasEzz/morphe-patches/commit/1ac8aa9e8))
* **YouTube - Minimal miniplayer:** Place the restored bar against the current navigation bar (#6544) ([ce7c32c29](https://github.com/0xAnasEzz/morphe-patches/commit/ce7c32c29))
* **YouTube - Continue watching on startup:** Keep the restored miniplayer label below the startup animation (#6298) ([8597f37f0](https://github.com/0xAnasEzz/morphe-patches/commit/8597f37f0))
* **YouTube - Comment search:** Show replies of the comments while searching (#6574) ([a98836515](https://github.com/0xAnasEzz/morphe-patches/commit/a98836515))

## [2.7.0-dev.5.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.5.fork.3) (2026-12-17)

### ✨ New Features

* **YouTube / YouTube Music:** Merge duplicated settings (#6591) ([55dd515b3](https://github.com/0xAnasEzz/morphe-patches/commit/55dd515b3))
* **YouTube - Navigation bar:** Add options to hide the account picture (#5995) ([ebf558efe](https://github.com/0xAnasEzz/morphe-patches/commit/ebf558efe))
* **YouTube:** Add `Restore home feed` patch (#5992) ([36bacb753](https://github.com/0xAnasEzz/morphe-patches/commit/36bacb753))

### 🐛 Bug Fixes

* **YouTube - Interface ambient colors:** "All subscriptions" page does not glow ([58d539057](https://github.com/0xAnasEzz/morphe-patches/commit/58d539057))
* **YouTube - SponsorBlock:** Skip buttons are in the middle of the player of a 4:3 video ([6402f0268](https://github.com/0xAnasEzz/morphe-patches/commit/6402f0268))
* **YouTube - Hide Shorts components:** 'Hide in home feed' hides the Shorts of the Home tab of channels ([46e5f1b32](https://github.com/0xAnasEzz/morphe-patches/commit/46e5f1b32))
* **YouTube - Spoof video streams:** Web clients fall back to another client for the next video with the screen off when the hidden page is given up ([f925235a8](https://github.com/0xAnasEzz/morphe-patches/commit/f925235a8))
* **YouTube - Hide layout components:** Primetime movies shelves and members-only feed cards are not hidden in the Home feed ([1d1007736](https://github.com/0xAnasEzz/morphe-patches/commit/1d1007736))

## [2.7.0-dev.5.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.5.fork.2) (2026-12-17)

### 🐛 Bug Fixes

* **YouTube - Hide layout components:** Scrolling the comments stutters, as the buffer of every comment is searched for the buttons of the comment composer ([78851ae0f](https://github.com/0xAnasEzz/morphe-patches/commit/78851ae0f))
* **YouTube - Theme:** Replace transparent tabs bar fallback with theme background color (#6587) ([633c99ae1](https://github.com/0xAnasEzz/morphe-patches/commit/633c99ae1))
* **YouTube - Glass menus:** Dialogs drawn as glass are wider than without the glass, as their window loses the margins of its background ([441de8b6d](https://github.com/0xAnasEzz/morphe-patches/commit/441de8b6d))
* **YouTube - Miniplayer:** Buttons of the glass minimal miniplayer type 2 are not drawn as glass ([452961c0f](https://github.com/0xAnasEzz/morphe-patches/commit/452961c0f))
* **YouTube - Glass menus:** Account switcher of the You tab is not drawn as glass in the dark theme ([67b537d4f](https://github.com/0xAnasEzz/morphe-patches/commit/67b537d4f))
* **YouTube - Hide layout components:** Filter videos of horizontal shelves by views with RenderNext (#6579) ([78775a31b](https://github.com/0xAnasEzz/morphe-patches/commit/78775a31b))
* **YouTube - Interface ambient colors:** Show the feed cards with the light theme ([ae140fd6c](https://github.com/0xAnasEzz/morphe-patches/commit/ae140fd6c))
* **YouTube - Glass player control buttons:** Blur the video behind the buttons on Android 12 and 13, and draw the SponsorBlock skip buttons as glass ([b776930f7](https://github.com/0xAnasEzz/morphe-patches/commit/b776930f7))
* **YouTube - Hide ads / Keyword content filter:** Hide the Premium shelves, the Primetime movies and the keyword shelves and posts with RenderNext ([8ee611614](https://github.com/0xAnasEzz/morphe-patches/commit/8ee611614))

## [2.7.0-dev.5.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.5.fork.1) (2026-12-17)

### ✨ New Features

* **YouTube - Hide player overlay buttons:** Add a background to the top buttons (#6551) ([7fefc6d47](https://github.com/0xAnasEzz/morphe-patches/commit/7fefc6d47))
* **Reddit - Navigation bar:** Add a live preview of the navigation bar to its settings (#6571) ([871cc05e4](https://github.com/0xAnasEzz/morphe-patches/commit/871cc05e4))
* **YouTube - Shorts action buttons:** Show the view count of Shorts (#6558) ([b008583cb](https://github.com/0xAnasEzz/morphe-patches/commit/b008583cb))
* **YouTube Music:** Add Share links of other music services patch (#6548) ([d2b81b4c1](https://github.com/0xAnasEzz/morphe-patches/commit/d2b81b4c1))
* **YouTube - Copy video link:** Add Copy link to the Shorts player menu (#6572) ([f0252bc4e](https://github.com/0xAnasEzz/morphe-patches/commit/f0252bc4e))
* **YouTube Music - Animated artwork:** Add option to exclude Apple Music artwork from the full-screen player (#6532) ([932a44ef9](https://github.com/0xAnasEzz/morphe-patches/commit/932a44ef9))
* **YouTube:** Add frosted player buttons (#6539) ([618539e5c](https://github.com/0xAnasEzz/morphe-patches/commit/618539e5c))

### 🐛 Bug Fixes

* **YouTube:** Video of a feed played inline and opened in the watch player plays in the background without media notification and headset buttons (#6573) ([72e1b0a11](https://github.com/0xAnasEzz/morphe-patches/commit/72e1b0a11))
* **YouTube / YouTube Music - Glass navigation bar:** Keep Settings in the bar without clipping the buttons (#6549) ([a740a6684](https://github.com/0xAnasEzz/morphe-patches/commit/a740a6684))
* **YouTube Music - Third-party lyrics:** Show the live lyrics strip when the player page is shown again (#6540) ([dd06a99f0](https://github.com/0xAnasEzz/morphe-patches/commit/dd06a99f0))
* **YouTube - Interface ambient colors:** Fill the playlist rows over their swipe background with the color of the glow ([7ceff9988](https://github.com/0xAnasEzz/morphe-patches/commit/7ceff9988))
* **YouTube - Feed view count:** Duration badge covers the text of a long view count on small thumbnails ([08198a92d](https://github.com/0xAnasEzz/morphe-patches/commit/08198a92d))
* **YouTube - Glass thumbnail badges:** Badges with a long text on small thumbnails are not drawn as glass ([61787657f](https://github.com/0xAnasEzz/morphe-patches/commit/61787657f))
* **YouTube - Interface ambient colors:** Hide the blurred image of a playlist header that ends above the header bottom ([0b39fb0c4](https://github.com/0xAnasEzz/morphe-patches/commit/0b39fb0c4))
* **YouTube - Interface ambient colors:** Keep the playlist rows over their swipe background opaque ([fe2458a1b](https://github.com/0xAnasEzz/morphe-patches/commit/fe2458a1b))
* **YouTube - Glass thumbnail badges:** Badges drawn before their thumbnail is loaded keep the dark background ([458d3bc58](https://github.com/0xAnasEzz/morphe-patches/commit/458d3bc58))
* **YouTube - Restore old video action bar:** Buttons of the layout with two rows do not start below the avatar ([27478416c](https://github.com/0xAnasEzz/morphe-patches/commit/27478416c))
* **YouTube - Hide status bar:** Fullscreen top bar keeps the insets of portrait on 20.51 - 21.48 ([d9f5fffc0](https://github.com/0xAnasEzz/morphe-patches/commit/d9f5fffc0))

### 🚀 Updated App Support

* **YouTube:** Add experimental support for `21.50.522` ([0f92486e4](https://github.com/0xAnasEzz/morphe-patches/commit/0f92486e4))

## [2.7.0-dev.4.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.4.fork.3) (2026-12-17)

### 🐛 Bug Fixes

* **YouTube - Interface ambient colors:** Let the glow through the history rows and glow on the downloads, playlists and comments opened from a notification ([b9045c3a7](https://github.com/0xAnasEzz/morphe-patches/commit/b9045c3a7))
* **YouTube - Hide video action buttons:** Hidden buttons leave gaps on tablets and an empty row in the classic layout ([168ab3e58](https://github.com/0xAnasEzz/morphe-patches/commit/168ab3e58))
* **YouTube - Navigation bar:** Record the blur of the glass navigation bar again without hiding its background ([af233aefa](https://github.com/0xAnasEzz/morphe-patches/commit/af233aefa))
* **YouTube - Fix page padding:** The row of subscribed channels shows on another tab after visiting Subscriptions (#6556) ([7b1296d84](https://github.com/0xAnasEzz/morphe-patches/commit/7b1296d84))
* **YouTube - Navigation bar:** Blur of the glass navigation bar does not follow the page on Android 12 and 13 ([9dc3c8416](https://github.com/0xAnasEzz/morphe-patches/commit/9dc3c8416))
* **YouTube - Smooth seekbar:** Seekbar is not smooth after a cold start until the controls are shown ([bcdc75f70](https://github.com/0xAnasEzz/morphe-patches/commit/bcdc75f70))

## [2.7.0-dev.4.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.4.fork.2) (2026-12-16)

### 🐛 Bug Fixes

* **YouTube - Restore original titles:** Fit card height to the shown title with RenderNext (#6545) ([f8e5f4995](https://github.com/0xAnasEzz/morphe-patches/commit/f8e5f4995))
* **YouTube Music - Animated artwork:** Like and dislike share one glass capsule ([806bfade6](https://github.com/0xAnasEzz/morphe-patches/commit/806bfade6))
* **YouTube - Playlist search:** The search button follows the color of the other action bar icons ([e6b11521c](https://github.com/0xAnasEzz/morphe-patches/commit/e6b11521c))
* **YouTube - Hide status bar:** The top bar of the fullscreen player is laid out below an empty bar on some devices ([2e933fcc9](https://github.com/0xAnasEzz/morphe-patches/commit/2e933fcc9))
* **YouTube - Ghost mode:** Like and Save Shorts of older app versions instead of signing in ([421abee21](https://github.com/0xAnasEzz/morphe-patches/commit/421abee21))

## [2.7.0-dev.4.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.4.fork.1) (2026-12-16)

### ✨ New Features

* **Reddit:** Add `Hide viewed posts` patch (#6493) ([6ffdbdee7](https://github.com/0xAnasEzz/morphe-patches/commit/6ffdbdee7))

### 🐛 Bug Fixes

* **YouTube - Interface ambient colors:** The status bar is transparent while a channel slides in ([2b09d0ec6](https://github.com/0xAnasEzz/morphe-patches/commit/2b09d0ec6))
* **YouTube - Open channel of live avatar:** The live ring opens the live video with RenderNext ([215521e17](https://github.com/0xAnasEzz/morphe-patches/commit/215521e17))
* **YouTube - Spoof video streams:** Web clients fall back to another client for the next video with the screen off ([d4a400201](https://github.com/0xAnasEzz/morphe-patches/commit/d4a400201))
* **YouTube - Hide layout components:** Shorts hidden by views leave empty cells with RenderNext (#6527) ([36917abd5](https://github.com/0xAnasEzz/morphe-patches/commit/36917abd5))
* **YouTube - Hide status bar:** The top bar of the fullscreen player is laid out below an empty bar ([998df43cd](https://github.com/0xAnasEzz/morphe-patches/commit/998df43cd))
* **YouTube - Ambient mode:** The details page of a channel is black while it slides out with back ([22929b742](https://github.com/0xAnasEzz/morphe-patches/commit/22929b742))
* **YouTube - Spoof video streams:** Preserve playbackStartConfig from app player config (#6510) ([8a71666b1](https://github.com/0xAnasEzz/morphe-patches/commit/8a71666b1))
* **YouTube - Voice over translation:** Prevent late Edge speech from starting while paused (#6517) ([0d712c490](https://github.com/0xAnasEzz/morphe-patches/commit/0d712c490))
* **YouTube Music - Apple Music player:** Show the thumbnail properly after reopening the player & Animated artwork (#6522) ([59d07588c](https://github.com/0xAnasEzz/morphe-patches/commit/59d07588c))

## [2.7.0-dev.3.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.7.0-dev.3.fork.1) (2026-12-16)

### ✨ New Features

* **YouTube - Feed card layout:** Remove the card layouts ([b8a270460](https://github.com/0xAnasEzz/morphe-patches/commit/b8a270460))
* **YouTube:** Add search to the Save to playlist menu and a Hide music playlists patch (#6056) ([197f5beb9](https://github.com/0xAnasEzz/morphe-patches/commit/197f5beb9))
* **YouTube - Captions:** Rework caption architecture for reliability and performance (#6499) ([535c14890](https://github.com/0xAnasEzz/morphe-patches/commit/535c14890))
* **YouTube - Captions:** Add "Captions in miniplayer" setting (#6486) ([78cbe8eb0](https://github.com/0xAnasEzz/morphe-patches/commit/78cbe8eb0))
* **YouTube:** Dim player toggle buttons while their feature is off ([e6a61b0ca](https://github.com/0xAnasEzz/morphe-patches/commit/e6a61b0ca))
* **YouTube - Save to Watch later:** Save videos with the command of the app ([cc70dc3b1](https://github.com/0xAnasEzz/morphe-patches/commit/cc70dc3b1))
* **Reddit:** Add `Disable swipe to delete notifications` patch (#6398) ([2a50fd259](https://github.com/0xAnasEzz/morphe-patches/commit/2a50fd259))
* **YouTube - DeArrow:** Add `Anonymize DeArrow usage` setting (#6436) ([34574cf9b](https://github.com/0xAnasEzz/morphe-patches/commit/34574cf9b))
* **YouTube Music:** Add `Apple Music player` patch (#6323) ([9092a9121](https://github.com/0xAnasEzz/morphe-patches/commit/9092a9121))
* **Reddit:** Add `Chat bubbles` patch (#6426) ([d562f72be](https://github.com/0xAnasEzz/morphe-patches/commit/d562f72be))

### 🐛 Bug Fixes

* **YouTube - Ambient mode:** Feed cards drawn again under the watch page stay opaque in part after the player is minimized ([b65c0cf88](https://github.com/0xAnasEzz/morphe-patches/commit/b65c0cf88))
* **YouTube / YouTube Music - Glass menus:** Sheets dragged on Samsung devices lose their blur ([641575506](https://github.com/0xAnasEzz/morphe-patches/commit/641575506))
* **YouTube - Force original audio:** 60 fps videos stutter after returning from faster playback to 1x (#6512) ([cfa966c0d](https://github.com/0xAnasEzz/morphe-patches/commit/cfa966c0d))
* **YouTube - Restore original titles:** Shorts shelf titles stay on the loading placeholder on 21.49+ ([2da15394b](https://github.com/0xAnasEzz/morphe-patches/commit/2da15394b))
* **YouTube / YouTube Music - Video effects:** Effects make HDR videos too saturated ([2bd477457](https://github.com/0xAnasEzz/morphe-patches/commit/2bd477457))
* **YouTube:** First row of the subscriptions feed is under the filter bar on tablets ([0574a22a5](https://github.com/0xAnasEzz/morphe-patches/commit/0574a22a5))
* **YouTube:** Navigation bar shows the default buttons until the home feed loads on 21.31 - 21.35 ([02cb70f9f](https://github.com/0xAnasEzz/morphe-patches/commit/02cb70f9f))
* **YouTube - Keyword content filter:** Shorts drawn by RenderNext are not hidden in search (#6506) ([5a8075d40](https://github.com/0xAnasEzz/morphe-patches/commit/5a8075d40))
* **YouTube - Force animations:** Icons of a closing floating menu turn into white squares ([bfe64a22a](https://github.com/0xAnasEzz/morphe-patches/commit/bfe64a22a))
* **YouTube:** Restore video flyout menu items across RenderNext layouts (#6489) ([af917c17a](https://github.com/0xAnasEzz/morphe-patches/commit/af917c17a))
* **YouTube - Captions:** Patching fails on YouTube 20.26 ([f1a894b60](https://github.com/0xAnasEzz/morphe-patches/commit/f1a894b60))
* **YouTube - Fullscreen video scale:** App crashes at launch with "Captions in picture-in-picture" on ([62677b03d](https://github.com/0xAnasEzz/morphe-patches/commit/62677b03d))
* **YouTube - Hide layout components:** Mixes are not hidden in search with RenderNext (#6503) ([a953c3c3a](https://github.com/0xAnasEzz/morphe-patches/commit/a953c3c3a))
* **YouTube - Ambient mode:** Keep the channel colors on its about page ([1556ff01a](https://github.com/0xAnasEzz/morphe-patches/commit/1556ff01a))
* **YouTube:** Video of a feed played inline keeps playing in the background without media notification and headset buttons ([e832e7439](https://github.com/0xAnasEzz/morphe-patches/commit/e832e7439))
* **YouTube - Glass thumbnail badges:** RenderNext duration badge has extra space on its left ([160e4556b](https://github.com/0xAnasEzz/morphe-patches/commit/160e4556b))
* **YouTube - Restore original titles:** Title placeholder of a RenderNext card laid out before it is shown can stay instead of the title ([1852c80e7](https://github.com/0xAnasEzz/morphe-patches/commit/1852c80e7))
* **YouTube - Hide layout components:** Post dislike button and comments preview are not hidden with RenderNext (#6494) ([cc32abf35](https://github.com/0xAnasEzz/morphe-patches/commit/cc32abf35))
* **YouTube - Hide layout components:** Preview comment and comment cards are not hidden with RenderNext (#6492) ([982e8f5fb](https://github.com/0xAnasEzz/morphe-patches/commit/982e8f5fb))
* **YouTube - Seekbar:** Support RenderNext side, inline, and rounded thumbnails when scrubbing (#6470) ([39edb3757](https://github.com/0xAnasEzz/morphe-patches/commit/39edb3757))
* **YouTube - Captions:** Hide PiP captions while the PiP setting is off (#6466) ([7b0df585e](https://github.com/0xAnasEzz/morphe-patches/commit/7b0df585e))
* **YouTube - Ambient mode:** Shorts glow stays after switching tabs and spreads under the comments (#6478) ([d7bf48b65](https://github.com/0xAnasEzz/morphe-patches/commit/d7bf48b65))
* **YouTube - Ambient mode:** Top bar of the home feed turns dark after scrolling or leaving the Shorts (#6479) ([0654992a0](https://github.com/0xAnasEzz/morphe-patches/commit/0654992a0))
* **YouTube - Ambient mode:** Fix RenderNext card backdrops and channel colors (#6481) ([d3e18123b](https://github.com/0xAnasEzz/morphe-patches/commit/d3e18123b))
* **YouTube - Hide layout components:** Comment buttons are not hidden with RenderNext (#6482) ([73b2d0ef0](https://github.com/0xAnasEzz/morphe-patches/commit/73b2d0ef0))
* **YouTube - Disable auto feed refresh:** Playlists do not refresh automatically after they become outdated ([f72b9709c](https://github.com/0xAnasEzz/morphe-patches/commit/f72b9709c))
* **YouTube - Ghost mode:** Like Shorts with the Like and Dislike buttons in one item instead of signing in ([22695acd3](https://github.com/0xAnasEzz/morphe-patches/commit/22695acd3))
* **YouTube / YouTube Music - Skip silence:** Videos and livestreams without sound play in a few seconds ([25e984ed5](https://github.com/0xAnasEzz/morphe-patches/commit/25e984ed5))
* **YouTube / YouTube Music - Glass menus:** Menus that grow after they are shown, such as the menu of the player with items of Morphe, are blurred only in part on Samsung devices ([c760a88a2](https://github.com/0xAnasEzz/morphe-patches/commit/c760a88a2))
* **YouTube - Feed card layout:** Feed cards that YouTube sends blend into the page with the interface ambient colors and the light theme ([18d2f1525](https://github.com/0xAnasEzz/morphe-patches/commit/18d2f1525))
* **YouTube - Hide layout components:** Movies page is empty with "Hide movies section" (#6472) ([d7d8f53c3](https://github.com/0xAnasEzz/morphe-patches/commit/d7d8f53c3))
* **YouTube - Playback speed:** Old playback speed menu cannot be dragged down to close it ([a0bac0e26](https://github.com/0xAnasEzz/morphe-patches/commit/a0bac0e26))
* **YouTube:** Lists of pages and menus already closed stay in memory, the app stutters more and more and runs out of memory ([928db3f5c](https://github.com/0xAnasEzz/morphe-patches/commit/928db3f5c))
* **YouTube - Hide video action buttons:** Like button is not hidden with RenderNext when every button is hidden (#6467) ([a3fedf4ee](https://github.com/0xAnasEzz/morphe-patches/commit/a3fedf4ee))
* **YouTube - Client side queue:** Multiple fixes and enhancements (#6440) ([5373dd45d](https://github.com/0xAnasEzz/morphe-patches/commit/5373dd45d))
* Drop trailing periods and long dashes from strings ([59dbd8aba](https://github.com/0xAnasEzz/morphe-patches/commit/59dbd8aba))
* **YouTube - Ghost mode:** Shorten toasts and drop long dashes ([7a704fc37](https://github.com/0xAnasEzz/morphe-patches/commit/7a704fc37))
* **YouTube - Hide layout components:** Info cards section parts are not hidden in the description with RenderNext (#6465) ([c245f645e](https://github.com/0xAnasEzz/morphe-patches/commit/c245f645e))
* **YouTube - Restore original titles:** Show the loading title on RenderNext cards ([b5109db5a](https://github.com/0xAnasEzz/morphe-patches/commit/b5109db5a))
* **YouTube - DeArrow:** Load the original thumbnail of RenderNext cards when the icon is tapped ([1916d7d07](https://github.com/0xAnasEzz/morphe-patches/commit/1916d7d07))
* **YouTube - Hide Shorts components:** Mouse wheel scrolls Shorts when "Disable vertical swiping" is on (#6452) ([1eb3012a4](https://github.com/0xAnasEzz/morphe-patches/commit/1eb3012a4))
* **YouTube - Hold gesture:** Keep speed lock badge on the player (#6455) ([22663fc54](https://github.com/0xAnasEzz/morphe-patches/commit/22663fc54))
* **YouTube - DeArrow:** Restore DeArrow titles and icon taps on RenderNext (#6454) ([b6420a57b](https://github.com/0xAnasEzz/morphe-patches/commit/b6420a57b))
* **YouTube:** Restore flyout buttons of classic cards drawn by RenderNext (#6446) ([093bdf8c7](https://github.com/0xAnasEzz/morphe-patches/commit/093bdf8c7))
* **YouTube - Ghost mode:** Stop anonymized requests from turning Autoplay on (#6406) ([b21d5b38f](https://github.com/0xAnasEzz/morphe-patches/commit/b21d5b38f))

## [2.6.1-dev.1.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.1-dev.1.fork.1) (2026-12-15)

### ✨ New Features

* **Settings:** Auto-export the settings to a file (#6346) ([128f3ba8b](https://github.com/0xAnasEzz/morphe-patches/commit/128f3ba8b))
* **YouTube Music:** Add `Player view count` patch (#6402) ([4c89df3e7](https://github.com/0xAnasEzz/morphe-patches/commit/4c89df3e7))
* **YouTube Music:** Add `Ask Music` patch (#6285) ([e856faf91](https://github.com/0xAnasEzz/morphe-patches/commit/e856faf91))
* **YouTube - Ghost mode:** Redraw the icons to match the player buttons (#6431) ([a45e49ce9](https://github.com/0xAnasEzz/morphe-patches/commit/a45e49ce9))

### 🐛 Bug Fixes

* **Spoof video stream:** Read gzip compressed SABR request bodies (#6439) ([cdfca5403](https://github.com/0xAnasEzz/morphe-patches/commit/cdfca5403))
* **YouTube / YT Music - Discord Rich Presence:** Log in to Discord in a WebView with root mounted installs (#6442) ([4409e3411](https://github.com/0xAnasEzz/morphe-patches/commit/4409e3411))
* **YouTube Music - Lyrics:** Keep synced words when a section label carries its own timings (#6425) ([368135529](https://github.com/0xAnasEzz/morphe-patches/commit/368135529))
* **YouTube - Hide layout components:** Chapters card and products label are not hidden in search with RenderNext (#6438) ([e7af53117](https://github.com/0xAnasEzz/morphe-patches/commit/e7af53117))
* **YouTube - Client side queue:** Restore adding videos from Home feed (#6418) ([35f5963dd](https://github.com/0xAnasEzz/morphe-patches/commit/35f5963dd))
* **YouTube:** Various RenderNext layout fixes (#6427) ([ad3875fc7](https://github.com/0xAnasEzz/morphe-patches/commit/ad3875fc7))
* **Reddit - Navigation bar:** Fill shortcut icons when selected (#6419) ([f3bf4d2cc](https://github.com/0xAnasEzz/morphe-patches/commit/f3bf4d2cc))
* **Reddit - Navigation bar:** Hide the profile ring when a shortcut is selected (#6420) ([e5c1e1562](https://github.com/0xAnasEzz/morphe-patches/commit/e5c1e1562))
* **YouTube - Hide layout components:** Community posts are not hidden in the feed with RenderNext (#6421) ([4bc3d9439](https://github.com/0xAnasEzz/morphe-patches/commit/4bc3d9439))
* **Settings:** Search bar of sub-pages is too tall ([7e51fbcbc](https://github.com/0xAnasEzz/morphe-patches/commit/7e51fbcbc))
* **YouTube Music - Android Auto:** Improve Home loading, startup and search (#6390) ([7957a6717](https://github.com/0xAnasEzz/morphe-patches/commit/7957a6717))
* **YouTube:** RenderNext support (#6375) ([23c1f0d31](https://github.com/0xAnasEzz/morphe-patches/commit/23c1f0d31))
* **YouTube - Spoof video streams:** Log the layout of SABR request bodies that cannot be read ([d42450a15](https://github.com/0xAnasEzz/morphe-patches/commit/d42450a15))
* **YouTube - Hide ads:** Shelves of the You tab are hidden when "Hide YouTube Premium promotions" is on ([25f092e33](https://github.com/0xAnasEzz/morphe-patches/commit/25f092e33))
* Morphe dialogs fail or crash when the app is left or recreated ([761071344](https://github.com/0xAnasEzz/morphe-patches/commit/761071344))
* **YouTube - AI channel filter:** Report dialog fails after leaving the app ([ece72e7c7](https://github.com/0xAnasEzz/morphe-patches/commit/ece72e7c7))

## [2.6.0-dev.14.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.14.fork.1) (2026-12-14)

### 🐛 Bug Fixes

* **YouTube / YouTube Music - Glass menus:** Wide buttons of the sheets have no background ([86d624d76](https://github.com/0xAnasEzz/morphe-patches/commit/86d624d76))
* **YouTube - Add to queue:** Open the native queue from the player overlay (#6393) ([fe81b9bab](https://github.com/0xAnasEzz/morphe-patches/commit/fe81b9bab))
* **YouTube Music - SponsorBlock:** Show segments over the played part and in the miniplayer (#6377) ([cd4169119](https://github.com/0xAnasEzz/morphe-patches/commit/cd4169119))
* **YouTube - Hide ads:** History shelf of the You tab is hidden when it shows a playlist and "Hide YouTube Premium promotions" is on ([b3a2b2317](https://github.com/0xAnasEzz/morphe-patches/commit/b3a2b2317))
* **YouTube Music - Third-party lyrics:** Correction of SpicyLyrics provider name (#6064) ([4aad86d2f](https://github.com/0xAnasEzz/morphe-patches/commit/4aad86d2f))
* **YouTube Music - Glass Miniplayer:** Button alignment (#6236) ([c245749a0](https://github.com/0xAnasEzz/morphe-patches/commit/c245749a0))
* **YouTube - Ambient mode:** Status bar of the Shorts does not blend with the dark fade of the top bar (#6376) ([cd870bc64](https://github.com/0xAnasEzz/morphe-patches/commit/cd870bc64))

## [2.6.0-dev.13.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.13.fork.2) (2026-12-13)

### ✨ New Features

* **YouTube - SponsorBlock:** Use one player button to vote on and create segments (#6374) ([b0d5263f4](https://github.com/0xAnasEzz/morphe-patches/commit/b0d5263f4))

### 🐛 Bug Fixes

* **YouTube - Hide status bar:** Status bar background keeps the height of the whole status bar on 21.49+ when the window is kept below the status bar ([b4933d07a](https://github.com/0xAnasEzz/morphe-patches/commit/b4933d07a))
* **YouTube - SponsorBlock:** Keep the skip button above the player buttons on all screens ([cfa5812de](https://github.com/0xAnasEzz/morphe-patches/commit/cfa5812de))
* **YouTube Music - Third-party lyrics:** Smooth secondary vocal transitions and synchronize tap-to-seek playback (#6343) ([14c3d1442](https://github.com/0xAnasEzz/morphe-patches/commit/14c3d1442))
* **YouTube:** Remove the patch that disables RenderNext (#6355) ([8c62f4886](https://github.com/0xAnasEzz/morphe-patches/commit/8c62f4886))
* **YouTube - Theme:** Feed cards that YouTube sends blend into the page with the default white light theme on 21.44+ ([df8002de4](https://github.com/0xAnasEzz/morphe-patches/commit/df8002de4))
* **YouTube - Miniplayer:** Docked minimal miniplayer continued on startup is not docked ([06911a91d](https://github.com/0xAnasEzz/morphe-patches/commit/06911a91d))

## [2.6.0-dev.13.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.13.fork.1) (2026-12-13)

### ✨ New Features

* **YouTube Music - Open other music player links:** Add TIDAL music link support (#6362) ([43ee1c4e7](https://github.com/0xAnasEzz/morphe-patches/commit/43ee1c4e7))
* **YouTube:** Add `Sleep timer button` patch, allow moving the player buttons in the old style (#6359) ([103fdbc52](https://github.com/0xAnasEzz/morphe-patches/commit/103fdbc52))
* **YouTube:** Add setting to move player buttons to the top or bottom (#6339) ([c4f2f8d85](https://github.com/0xAnasEzz/morphe-patches/commit/c4f2f8d85))
* **YouTube Music - Navigation Bar:** Add buttons order (#6332) ([677c928a9](https://github.com/0xAnasEzz/morphe-patches/commit/677c928a9))
* **Reddit:** Add `Saved tab in Home` patch (#6297) ([14023800a](https://github.com/0xAnasEzz/morphe-patches/commit/14023800a))
* **YouTube Music:** Enhanced Playback Speed & Pitch (#6278) ([42cd0c7a2](https://github.com/0xAnasEzz/morphe-patches/commit/42cd0c7a2))
* **Reddit:** Add `Hide in-app toasts` patch (#6300) ([569af2ea6](https://github.com/0xAnasEzz/morphe-patches/commit/569af2ea6))
* Use the same design for all dialogs and bottom sheets ([aa7d624d5](https://github.com/0xAnasEzz/morphe-patches/commit/aa7d624d5))
* **YouTube Music - Navigation Bar:** Add option to show Downloads button in navigation bar (#6308) ([c466eae93](https://github.com/0xAnasEzz/morphe-patches/commit/c466eae93))
* **GmsCore support:** Add "Sign in to Google apps" setting (#6189) ([ff94048b8](https://github.com/0xAnasEzz/morphe-patches/commit/ff94048b8))
* **YouTube Music:** Shuffle only unplayed album tracks (#6166) ([f64a1dd4b](https://github.com/0xAnasEzz/morphe-patches/commit/f64a1dd4b))
* **YouTube Music:** Import TTML user files (#6183) ([b79f834df](https://github.com/0xAnasEzz/morphe-patches/commit/b79f834df))
* **YouTube - Seekbar:** Show thumbnail scrub bar on hold, add preview-only option, and keep bar left-to-right in RTL (#6277) ([93c66ca0a](https://github.com/0xAnasEzz/morphe-patches/commit/93c66ca0a))
* **YouTube - Ghost mode:** Restore Subscribe, Shorts like/dislike, and fullscreen Save buttons (#6270) ([cd1821f3d](https://github.com/0xAnasEzz/morphe-patches/commit/cd1821f3d))
* **YouTube - Ghost mode:** Hide Discord Rich Presence while Ghost mode is on (#6282) ([bf401ef3d](https://github.com/0xAnasEzz/morphe-patches/commit/bf401ef3d))
* **YouTube - Ghost mode:** Allow commenting while Ghost mode is active (#6269) ([9337280b7](https://github.com/0xAnasEzz/morphe-patches/commit/9337280b7))
* **Reddit:** Add `Navigation label size` patch (#6235) ([e09211744](https://github.com/0xAnasEzz/morphe-patches/commit/e09211744))
* **YouTube - Android Auto parked app mode:** Add "Enable Parked Mode (Game Mode)" option (#6262) ([711bb376f](https://github.com/0xAnasEzz/morphe-patches/commit/711bb376f))
* **YouTube Music - Third-party lyrics:** Canvas background (#6206) ([0bae327c1](https://github.com/0xAnasEzz/morphe-patches/commit/0bae327c1))
* **YouTube - Seekbar:** Add "Scrub thumbnails to preview" setting (#6213) ([fd02ff98f](https://github.com/0xAnasEzz/morphe-patches/commit/fd02ff98f))
* **Reddit - Subreddit filters:** Add option to hide posts by community name regex (#6212) ([68c86c4f6](https://github.com/0xAnasEzz/morphe-patches/commit/68c86c4f6))
* **YouTube:** Add `Glass thumbnail badges` patch (#6239) ([b8cf439ff](https://github.com/0xAnasEzz/morphe-patches/commit/b8cf439ff))
* **YouTube Music - Animated artwork:** Add full-screen animated player mode (#6190) ([f9079d94a](https://github.com/0xAnasEzz/morphe-patches/commit/f9079d94a))
* **Reddit:** Add `Rounded post cards` patch (#6176) ([898ee98e0](https://github.com/0xAnasEzz/morphe-patches/commit/898ee98e0))
* **YouTube Music - Change start page:** Add "Device files", "Downloads", "Moods and genres", "New releases", "Uploads" ([ef39987cd](https://github.com/0xAnasEzz/morphe-patches/commit/ef39987cd))
* **YouTube - Change start page:** Add "Your videos", "Premium member hub", "Purchases" ([35502c798](https://github.com/0xAnasEzz/morphe-patches/commit/35502c798))
* **Settings:** Morphe Search hint and AI glow on the new search bars (#6222) ([be3ba4aa3](https://github.com/0xAnasEzz/morphe-patches/commit/be3ba4aa3))
* **Settings:** Search on every settings page (#6220) ([b31821d18](https://github.com/0xAnasEzz/morphe-patches/commit/b31821d18))
* **YouTube - Ambient mode:** With "Enhanced Ambient mode", the cards of "Feed card layout" below the player are see-through as on the home feed with "Interface ambient colors" ([1806114bc](https://github.com/0xAnasEzz/morphe-patches/commit/1806114bc))
* **YouTube Music - Third-party lyrics:** Add Gemini Nano fallback (#6158) ([a8867d797](https://github.com/0xAnasEzz/morphe-patches/commit/a8867d797))
* **Reddit - Feed auto-scroll:** Play/pause button in the navigation bar (#6165) ([06fbf21fe](https://github.com/0xAnasEzz/morphe-patches/commit/06fbf21fe))
* **YouTube - Force animations:** Move the seekbar progress continuously unless the animations are forced off ([9a81c720c](https://github.com/0xAnasEzz/morphe-patches/commit/9a81c720c))
* **YouTube - Hide Shorts components:** Add "Disable vertical swiping" setting (#6164) ([e382fe747](https://github.com/0xAnasEzz/morphe-patches/commit/e382fe747))
* **YouTube Music:** Add `Casting` patch (#6159) ([289e2a558](https://github.com/0xAnasEzz/morphe-patches/commit/289e2a558))
* **YouTube - Force animations:** Fade and zoom the floating menus in and out also when the animations are set to default ([ee7f079e3](https://github.com/0xAnasEzz/morphe-patches/commit/ee7f079e3))
* **YouTube - Navigation bar:** Add "Hide You button" setting (#6133) ([e459216f8](https://github.com/0xAnasEzz/morphe-patches/commit/e459216f8))
* **YouTube - Force animations:** Floating menus open out of the button that opens them and close back into it ([985e50693](https://github.com/0xAnasEzz/morphe-patches/commit/985e50693))
* **YouTube - Smooth seekbar:** Buffered part of the seekbar grows with a transition ([f70f526ba](https://github.com/0xAnasEzz/morphe-patches/commit/f70f526ba))
* **YouTube Music:** Glass player actions buttons (#6024) ([2069e1566](https://github.com/0xAnasEzz/morphe-patches/commit/2069e1566))
* **Reddit - Hide comment flairs and badges:** Add option to hide user avatars in comments (#6070) ([6792d65eb](https://github.com/0xAnasEzz/morphe-patches/commit/6792d65eb))
* **YouTube - Niconico comments:** Add font color, comment filter, and auto-translation (#6129) ([541d30a02](https://github.com/0xAnasEzz/morphe-patches/commit/541d30a02))
* **Reddit:** Add `Show post text in feed` patch (#5897) ([513a6b319](https://github.com/0xAnasEzz/morphe-patches/commit/513a6b319))
* **YouTube Music - Open other music player links:** Open playlist links (#5978) ([00a0f4bc8](https://github.com/0xAnasEzz/morphe-patches/commit/00a0f4bc8))
* **YouTube:** Add `Discord Rich Presence` patch (#6142) ([c7b8cd7e0](https://github.com/0xAnasEzz/morphe-patches/commit/c7b8cd7e0))
* **YouTube:** Add `Playlist cleanup` patch (#6059) ([b4126665f](https://github.com/0xAnasEzz/morphe-patches/commit/b4126665f))
* **YouTube - Ambient mode:** Add battery saving mode for Enhanced Ambient mode (#6095) ([731d1e4d0](https://github.com/0xAnasEzz/morphe-patches/commit/731d1e4d0))
* **YouTube Music:** Add Gradient effects patch (#6074) ([549de353c](https://github.com/0xAnasEzz/morphe-patches/commit/549de353c))

### 🔧 Improvements

* **YouTube - Ambient mode:** Cut watch-page UI overhead and fix see-through and theme color bugs (#6149) ([1aa88e856](https://github.com/0xAnasEzz/morphe-patches/commit/1aa88e856))
* **YouTube - Ambient mode:** Speed up light calculation and cut buffer memory (#6148) ([5dfc10fa9](https://github.com/0xAnasEzz/morphe-patches/commit/5dfc10fa9))
* **YouTube - Ambient mode:** Speed up Shorts and feed color sampling and fix pure-black and search leaks (#6108) ([7bccd4e68](https://github.com/0xAnasEzz/morphe-patches/commit/7bccd4e68))

### 🐛 Bug Fixes

* **YouTube - Navigation bar:** Glass navigation bar loses its blur after it auto-hides on scroll ([14475448e](https://github.com/0xAnasEzz/morphe-patches/commit/14475448e))
* **YouTube:** App can crash when the element config enables RenderNext for elements styled with CSS ([8d12c51a6](https://github.com/0xAnasEzz/morphe-patches/commit/8d12c51a6))
* **Settings:** Validate settings imports before applying them (#6354) ([1aa80510b](https://github.com/0xAnasEzz/morphe-patches/commit/1aa80510b))
* **YouTube - Hide status bar:** Empty bar above the top bars on 21.49+ when the window is kept below the status bar ([103ad6f28](https://github.com/0xAnasEzz/morphe-patches/commit/103ad6f28))
* **YouTube Music - Smart Downloads:** Do not save the next song's title on the previous song after a skip (#6291) ([551ae32cd](https://github.com/0xAnasEzz/morphe-patches/commit/551ae32cd))
* **YouTube Music - Animated artwork:** Spotify Canvas appears on podcast episodes (#6347) ([18b0477a5](https://github.com/0xAnasEzz/morphe-patches/commit/18b0477a5))
* **YouTube - Open channel of live avatar:** Live avatar of the channel bar of the watch page opens the live video ([852e44765](https://github.com/0xAnasEzz/morphe-patches/commit/852e44765))
* **YouTube - Navigation bar:** Keep the inline player in place while the bar slides on scroll ([b7b581635](https://github.com/0xAnasEzz/morphe-patches/commit/b7b581635))
* **YouTube - Open channel of live avatar:** Live avatar opens the live video in landscape on tablets ([69c1f00a4](https://github.com/0xAnasEzz/morphe-patches/commit/69c1f00a4))
* **YouTube Music - Third-party lyrics:** minor bugs fix (#6316) ([c6da2e87e](https://github.com/0xAnasEzz/morphe-patches/commit/c6da2e87e))
* **YouTube:** Tinted icons change the shared state of their resource ([41500434e](https://github.com/0xAnasEzz/morphe-patches/commit/41500434e))
* **YouTube - Ambient mode:** Settings open see-through after a channel page ([dd3406dc5](https://github.com/0xAnasEzz/morphe-patches/commit/dd3406dc5))
* **YouTube - Ambient mode:** Status bar of the Shorts does not blend with the top bar on older targets (#6338) ([579e3cb57](https://github.com/0xAnasEzz/morphe-patches/commit/579e3cb57))
* **YouTube - Playlist cleanup:** Clean up the liked videos ([4e902b798](https://github.com/0xAnasEzz/morphe-patches/commit/4e902b798))
* **YouTube - Hide layout components:** Members-only videos, movies shelves and YouTube Premium shelves are not hidden in the Home feed ([7918e67b5](https://github.com/0xAnasEzz/morphe-patches/commit/7918e67b5))
* **YouTube - Ambient mode:** Search results page shows a black frame before its glow while it opens ([1b420e2dd](https://github.com/0xAnasEzz/morphe-patches/commit/1b420e2dd))
* **YouTube - Glass thumbnail badges:** Duration badge does not follow the thumbnail while a video is swiped to be removed from 'Watch later' ([6f6fa8e82](https://github.com/0xAnasEzz/morphe-patches/commit/6f6fa8e82))
* **YouTube - Hide status bar:** Remove "Fix status bar covering the top bars" setting and always keep the status bar from covering the top bars ([e5c159037](https://github.com/0xAnasEzz/morphe-patches/commit/e5c159037))
* **YouTube - Discord Rich Presence:** Discord login is not used if the Discord app is installed ([eaaa3cbf4](https://github.com/0xAnasEzz/morphe-patches/commit/eaaa3cbf4))
* **YouTube - Keyword content filter:** Videos are not hidden by handle keywords on Home and Subscriptions (#6309) ([f96858089](https://github.com/0xAnasEzz/morphe-patches/commit/f96858089))
* **Settings - Credits:** Scroll the contributor popout under the list header ([2aa982655](https://github.com/0xAnasEzz/morphe-patches/commit/2aa982655))
* **YouTube Music - Lyrics:** Open lyrics when the Lyrics button is scrolled off-screen (#6307) ([240d29184](https://github.com/0xAnasEzz/morphe-patches/commit/240d29184))
* **YouTube - Miniplayer:** Place the minimal bar for the new window after a rotation ([165cd62b1](https://github.com/0xAnasEzz/morphe-patches/commit/165cd62b1))
* **YouTube - Glass thumbnail badges:** Duration badge of the videos of the watch history is not drawn as glass ([89e9f937d](https://github.com/0xAnasEzz/morphe-patches/commit/89e9f937d))
* **YouTube - Glass menus:** Top edge of the glass of the list of the qualities moves while the list scrolls in landscape ([90846f5bb](https://github.com/0xAnasEzz/morphe-patches/commit/90846f5bb))
* **YouTube - Feed card layout:** Playlists below the player keep the classic layout ([391a158b9](https://github.com/0xAnasEzz/morphe-patches/commit/391a158b9))
* **YouTube - Feed view count:** View count badge is not shown on some videos of a playlist of songs ([8f17c5eec](https://github.com/0xAnasEzz/morphe-patches/commit/8f17c5eec))
* **YouTube - Interface ambient colors:** Tabs bar of a channel shows a card of the home feed while going back with a gesture ([e2196214a](https://github.com/0xAnasEzz/morphe-patches/commit/e2196214a))
* **YouTube - Interface ambient colors:** Cards are cut between glowing and dark while a playlist slides in ([09d7ae483](https://github.com/0xAnasEzz/morphe-patches/commit/09d7ae483))
* **YouTube - Glass thumbnail badges:** View count badges lose their blur and outline while a channel opened from the home feed slides in ([af3ad1ae7](https://github.com/0xAnasEzz/morphe-patches/commit/af3ad1ae7))
* **YouTube - Interface ambient colors:** Part of the subscriptions feed turns black when the notifications tab is opened ([6ac22ada1](https://github.com/0xAnasEzz/morphe-patches/commit/6ac22ada1))
* **YouTube - Interface ambient colors:** Image of the empty subscriptions feed does not glow ([b49956bd5](https://github.com/0xAnasEzz/morphe-patches/commit/b49956bd5))
* **YouTube - Interface ambient colors:** Notifications do not glow with the colors of the home feed ([33ed2273b](https://github.com/0xAnasEzz/morphe-patches/commit/33ed2273b))
* **YouTube - Interface ambient colors:** Search page opened from the home feed loses its glow when the app returns from the background ([022293827](https://github.com/0xAnasEzz/morphe-patches/commit/022293827))
* **YouTube - Interface ambient colors:** Status bar glow jumps to the colors of the last channel when a channel is opened from the home feed ([5fe8d22d0](https://github.com/0xAnasEzz/morphe-patches/commit/5fe8d22d0))
* **YouTube - Interface ambient colors:** Home feed cards show their blurred thumbnail while a channel opened from them slides in ([4dae631d6](https://github.com/0xAnasEzz/morphe-patches/commit/4dae631d6))
* **YouTube - Hide layout components:** "Hide tap and hold gradient" does not hide the gradient when sliding to speed up (#6283) ([494187a37](https://github.com/0xAnasEzz/morphe-patches/commit/494187a37))
* **YouTube - Force animations:** Closing a floating menu with an image decoded by the GPU shows a snapshot failure toast ([e6eb526d2](https://github.com/0xAnasEzz/morphe-patches/commit/e6eb526d2))
* **YouTube - Ghost mode:** Fix watch page and Shorts failing to load when requests are anonymized (#6268) ([2cc58a514](https://github.com/0xAnasEzz/morphe-patches/commit/2cc58a514))
* **Reddit - Post side panel:** Profile or subreddit opened from a post opens behind the post bottom sheet (#6258) ([230184148](https://github.com/0xAnasEzz/morphe-patches/commit/230184148))
* **YouTube Music - Third-party lyrics:** Keep translate-only and romanize-only mode on after a track with nothing to convert (#6259) ([05a8cbaee](https://github.com/0xAnasEzz/morphe-patches/commit/05a8cbaee))
* **Reddit - Post quick buttons:** Reflect followed state in the Follow button (#6272) ([7e5f99c0b](https://github.com/0xAnasEzz/morphe-patches/commit/7e5f99c0b))
* **Reddit - Private browsing mode:** Support `2026.40.0` ([f50bd5b19](https://github.com/0xAnasEzz/morphe-patches/commit/f50bd5b19))
* **Reddit - Video picture-in-picture:** Support `2026.40.0` ([eb9581fe3](https://github.com/0xAnasEzz/morphe-patches/commit/eb9581fe3))
* **Reddit - Home feed tabs:** Support `2026.40.0` ([492527e1f](https://github.com/0xAnasEzz/morphe-patches/commit/492527e1f))
* **YouTube - Captions:** Preserve publisher styling and decouple appearance from Android settings (#6240) ([db79a4ab4](https://github.com/0xAnasEzz/morphe-patches/commit/db79a4ab4))
* **Reddit - See-through status bar:** Support `2026.40.0` ([e916dd21a](https://github.com/0xAnasEzz/morphe-patches/commit/e916dd21a))
* **Reddit - Post quick buttons:** Support `2026.40.0` ([60328f112](https://github.com/0xAnasEzz/morphe-patches/commit/60328f112))
* **Reddit - Rounded post cards:** Apply `Rounded post cards` to all posts (#6281) ([f20c94ec9](https://github.com/0xAnasEzz/morphe-patches/commit/f20c94ec9))
* **YouTube - Interface ambient colors:** Search bar of the home feed is black and the status bar of the 'You' tab is transparent while scrolling ([104c1a3cb](https://github.com/0xAnasEzz/morphe-patches/commit/104c1a3cb))
* **Reddit - Rounded post cards:** Support `2026.40.0` ([ab465020b](https://github.com/0xAnasEzz/morphe-patches/commit/ab465020b))
* **YouTube - Downloads:** Removing a video downloaded in-app downloads it again after the download mode is changed ([2742c56e4](https://github.com/0xAnasEzz/morphe-patches/commit/2742c56e4))
* **YouTube - Interface ambient colors:** Search pages and 'You' tab do not glow with the colors of the home feed ([625169143](https://github.com/0xAnasEzz/morphe-patches/commit/625169143))
* **YouTube - Advanced video quality menu:** Drag handle does not scroll with the list of the qualities in landscape ([9f31eb9cc](https://github.com/0xAnasEzz/morphe-patches/commit/9f31eb9cc))
* **YouTube:** Background audio is muted on Android 17 after another activity of the app was opened ([6465423bf](https://github.com/0xAnasEzz/morphe-patches/commit/6465423bf))
* **YouTube - Feed card layout:** Back button closes the comments panel that the cards of the watch page open ([3fef181a2](https://github.com/0xAnasEzz/morphe-patches/commit/3fef181a2))
* **YouTube Music - Third-party lyrics:** Stop the lyrics panel ticker while the app is in the background (#6257) ([17d93790b](https://github.com/0xAnasEzz/morphe-patches/commit/17d93790b))
* **YouTube Music- Glass Navigation Bar:** Button spacing ignored when merged is on (#6256) ([130566138](https://github.com/0xAnasEzz/morphe-patches/commit/130566138))
* **YouTube - Ambient mode:** Fix channel ambient colors on newer YouTube layouts (#6249) ([b69c17bf6](https://github.com/0xAnasEzz/morphe-patches/commit/b69c17bf6))
* **YouTube - Downloads:** Add 'Export' video download mode with audio/language selection (#6218) ([ea3ba1b8c](https://github.com/0xAnasEzz/morphe-patches/commit/ea3ba1b8c))
* **YouTube - Feed card layout:** Mixes converted to cards are drawn as videos, with the action buttons and without the background below the thumbnail ([722ca1c58](https://github.com/0xAnasEzz/morphe-patches/commit/722ca1c58))
* **YouTube - Ambient mode:** The related videos cards under the player were sometimes displayed cut in half when the new card style card with glow was forced on ([b1e1e15e4](https://github.com/0xAnasEzz/morphe-patches/commit/b1e1e15e4))
* **YouTube - Interface ambient colors:** Status bar is partly black while going back from a channel ([c55140acd](https://github.com/0xAnasEzz/morphe-patches/commit/c55140acd))
* **YouTube - Ambient mode:** App can crash when going back to the home feed from Shorts with "Interface ambient colors" ([6626afba2](https://github.com/0xAnasEzz/morphe-patches/commit/6626afba2))
* **YouTube - Interface ambient colors:** Fade the status bar glow while the search page slides in and out ([78381d62e](https://github.com/0xAnasEzz/morphe-patches/commit/78381d62e))
* **YouTube - Interface ambient colors:** Home feed cards lose their tint while a channel opened from them slides in ([676229a63](https://github.com/0xAnasEzz/morphe-patches/commit/676229a63))
* **YouTube - Ambient mode:** Fix channel ambient colors with custom foreground themes (#6223) ([b7b6b42cb](https://github.com/0xAnasEzz/morphe-patches/commit/b7b6b42cb))
* **YouTube - DeArrow:** Thumbnails that YouTube blurs as sensitive content are not blurred with DeArrow thumbnails or still captures, add "Show unblurred thumbnails" setting ([bda029976](https://github.com/0xAnasEzz/morphe-patches/commit/bda029976))
* **YouTube - Disable auto feed refresh:** Search opens without the search query after going back to search results from a page opened after changing a search filter ([4a58f5438](https://github.com/0xAnasEzz/morphe-patches/commit/4a58f5438))
* **YouTube - Downloads:** Keep saved videos playable in regions with free offline downloads (#6214) ([eaf7df76a](https://github.com/0xAnasEzz/morphe-patches/commit/eaf7df76a))
* **YouTube - Downloads:** Downloading recommended videos may not show export flyout m enu ([cf0efe86e](https://github.com/0xAnasEzz/morphe-patches/commit/cf0efe86e))
* **YouTube - Force animations:** Closing a glass floating menu shows a snapshot failure toast on Android 12 and 13 ([082a3d7a1](https://github.com/0xAnasEzz/morphe-patches/commit/082a3d7a1))
* **YouTube Music - Animated artwork:** Spotify Canvas fails to show with an error about TextureView foreground drawable ([a886d7134](https://github.com/0xAnasEzz/morphe-patches/commit/a886d7134))
* **YouTube Music - Third-party lyrics:** Providers fail on devices that format digits with non ASCII characters (#6193) ([cb88b5835](https://github.com/0xAnasEzz/morphe-patches/commit/cb88b5835))
* **Settings - Color picker:** Color is reset to the default on devices that format digits with non ASCII characters (#6192) ([0578e5cd2](https://github.com/0xAnasEzz/morphe-patches/commit/0578e5cd2))
* **Reddit - Post quick buttons:** Reflect saved state in the Save button (#6124) ([064f453d4](https://github.com/0xAnasEzz/morphe-patches/commit/064f453d4))
* **YouTube - Remove background playback restrictions:** Video resumes after the screen is unlocked ([51cab6eb5](https://github.com/0xAnasEzz/morphe-patches/commit/51cab6eb5))
* **YouTube - Navigation bar:** Selected button indicator of the glass navigation bar cuts a long label with its round corners ([919b5bfc3](https://github.com/0xAnasEzz/morphe-patches/commit/919b5bfc3))
* **YouTube - DeArrow:** Do not show the DeArrow icon on the titles of the watch page and description panel when only the thumbnail is replaced ([03283402f](https://github.com/0xAnasEzz/morphe-patches/commit/03283402f))
* **YouTube - Ambient mode:** Extend Interface ambient colors to the tablet Subscriptions sidebar (#6175) ([92e14013c](https://github.com/0xAnasEzz/morphe-patches/commit/92e14013c))
* **YouTube - Ambient mode:** Feed cards show cut off colors for a moment when the search opens with `Interface ambient colors` ([b3fc9e1a3](https://github.com/0xAnasEzz/morphe-patches/commit/b3fc9e1a3))
* **YouTube - Hide status bar:** Top buttons of the player overlay move down after leaving fullscreen on devices with a display cutout ([c3eafdb88](https://github.com/0xAnasEzz/morphe-patches/commit/c3eafdb88))
* **Reddit - Glass navigation bar:** Content of static screens is not drawn behind the bar (#6168) (#6173) ([41825ed0b](https://github.com/0xAnasEzz/morphe-patches/commit/41825ed0b))
* **YouTube - Hide Shorts components:** Pulling down on the first Short loads new Shorts when "Disable vertical swiping" is on (#6171) ([50ec7c2f0](https://github.com/0xAnasEzz/morphe-patches/commit/50ec7c2f0))
* **YouTube Music - Android Auto:** Slow first request after boot returns nothing (#6138) ([68afacce8](https://github.com/0xAnasEzz/morphe-patches/commit/68afacce8))
* **YouTube - DeArrow:** Do not show the DeArrow icon on the loading video title when only the thumbnail is replaced ([e21c01fd6](https://github.com/0xAnasEzz/morphe-patches/commit/e21c01fd6))
* **YouTube - Navigation bar:** Back arrow of the search does nothing when the search is opened from the wide search bar with the toolbar search button hidden ([64515f85e](https://github.com/0xAnasEzz/morphe-patches/commit/64515f85e))
* **YouTube - Ambient mode:** Keep Interface ambient colors from tinting inline feed previews (#6180) ([4d08194a7](https://github.com/0xAnasEzz/morphe-patches/commit/4d08194a7))
* **YouTube - Playback speed:** "isPlaybackRateSelectorMenuVisible failure" error when opening the speed menu in a resizable window ([810187fe7](https://github.com/0xAnasEzz/morphe-patches/commit/810187fe7))
* **YouTube - DeArrow:** Do not show the DeArrow icon on the player title when only the thumbnail is replaced ([3dba42c6c](https://github.com/0xAnasEzz/morphe-patches/commit/3dba42c6c))
* **YouTube - Miniplayer:** Glass of the minimal bar stays at the place of the bar while the player expands after a tap ([21a2d8b65](https://github.com/0xAnasEzz/morphe-patches/commit/21a2d8b65))
* **YouTube - Advanced video quality menu:** "addDragHandle failure" error when opening the quality menu on YouTube 21.27 and lower ([4ace3c671](https://github.com/0xAnasEzz/morphe-patches/commit/4ace3c671))
* **YouTube - Discord Rich Presence:** "Must call on the main thread" error when YouTube sets the playback state from a player thread ([235240cac](https://github.com/0xAnasEzz/morphe-patches/commit/235240cac))
* **YouTube - Feed view count:** Show the badge on a card that enters the list without a delay ([c8a47bfee](https://github.com/0xAnasEzz/morphe-patches/commit/c8a47bfee))
* **YouTube:** Feed thumbnail badges are missing on the cards whose title shows the DeArrow icon, such as the rows of a playlist of videos of the same channels ([ad181be77](https://github.com/0xAnasEzz/morphe-patches/commit/ad181be77))
* **YouTube Music - Remember shuffle state:** Queue is not shuffled after restarting the app ([fb31de822](https://github.com/0xAnasEzz/morphe-patches/commit/fb31de822))
* **YouTube - Hide layout components:** "Hide filter bar in search results" does not hide the filter bar shown as the first item of the search results ([b43f5542a](https://github.com/0xAnasEzz/morphe-patches/commit/b43f5542a))
* **YouTube - Remove background playback restrictions:** Paused video resumes after the screen is unlocked when the decoder fails to start again ([99b758461](https://github.com/0xAnasEzz/morphe-patches/commit/99b758461))
* **YouTube - Hide status bar:** Top bars leave an empty bar on 21.49+ when the device keeps the window below the status bar ([6aba1e11c](https://github.com/0xAnasEzz/morphe-patches/commit/6aba1e11c))
* **YouTube - Feed card layout:** Cards that YouTube sends blend into the page with Interface ambient colors and the light theme in the default layout ([36e0d3bfd](https://github.com/0xAnasEzz/morphe-patches/commit/36e0d3bfd))
* **YouTube - Interface ambient colors:** Keep the avatar glow of the cards hidden while the feed scrolls ([e8a963735](https://github.com/0xAnasEzz/morphe-patches/commit/e8a963735))
* **YouTube - Hide video action buttons:** "Hide Download button" and "Hide Thanks button" don't hide the buttons that YouTube sends without an icon name ([13f4d091e](https://github.com/0xAnasEzz/morphe-patches/commit/13f4d091e))
* **YouTube - Navigation bar:** Touch feedback of the glass navigation bar overflows the capsule ([d387f7abc](https://github.com/0xAnasEzz/morphe-patches/commit/d387f7abc))
* **YouTube - Miniplayer:** Title and channel of the glass minimal miniplayer jump to the left when the player becomes the bar after a slide ([05564a937](https://github.com/0xAnasEzz/morphe-patches/commit/05564a937))
* **YouTube - Ambient mode:** Feed cards blend into the page with `Interface ambient colors` and the light theme ([303ebaa67](https://github.com/0xAnasEzz/morphe-patches/commit/303ebaa67))
* **YouTube - Miniplayer:** Buttons and texts of the minimal miniplayer fade in as soon as the player starts sliding down, instead of from halfway ([e59e89927](https://github.com/0xAnasEzz/morphe-patches/commit/e59e89927))
* **YouTube - Feed card layout:** Title and action button icons of the converted cards, such as the related videos, are not bold like the cards of Home, and the card layouts keep the style of YouTube if YouTube changes it ([c53b240a5](https://github.com/0xAnasEzz/morphe-patches/commit/c53b240a5))
* **Reddit - Customize post layout:** Hide the mod badge of all posts and the separator before the website of link posts (#6071) ([3b1025f78](https://github.com/0xAnasEzz/morphe-patches/commit/3b1025f78))
* **YouTube - Captions:** App freezes and runs out of memory with long caption tracks (#6147) ([a6829130e](https://github.com/0xAnasEzz/morphe-patches/commit/a6829130e))
* **YouTube - Player icon style:** Apply styles to the play button on all targets (#6157) ([a1d4f869e](https://github.com/0xAnasEzz/morphe-patches/commit/a1d4f869e))
* **YouTube - Playlist cleanup:** Use generated view IDs for radio groups and guard number label ([df6aec403](https://github.com/0xAnasEzz/morphe-patches/commit/df6aec403))
* **Settings - Credits:** Use Android 8+ compatible date and URL encoding APIs ([2293d4b88](https://github.com/0xAnasEzz/morphe-patches/commit/2293d4b88))
* **YouTube Music - Third-party lyrics:** Temporary offset hint no longer covers the lyrics buttons ([fbe940d07](https://github.com/0xAnasEzz/morphe-patches/commit/fbe940d07))
* **YouTube:** Player menu items added by Morphe, such as "Video effects", are missing in the menu of downloaded videos ([d9ff30f35](https://github.com/0xAnasEzz/morphe-patches/commit/d9ff30f35))
* **YouTube:** App crashes after a restart with "Invalid CSSValue type" on 21.46+ (#6126) ([85486cc67](https://github.com/0xAnasEzz/morphe-patches/commit/85486cc67))
* **Reddit - Collapse all comments:** Match action button spacing (#6121) ([30e08adff](https://github.com/0xAnasEzz/morphe-patches/commit/30e08adff))
* **YouTube Music - Navigation bar:** Glass navigation bar selected button, touch feedback, width and corners (#6102) ([611263e41](https://github.com/0xAnasEzz/morphe-patches/commit/611263e41))
* **YouTube - Hide layout components:** Explore menu items shown as tabs at the top of Home are not hidden, and add "Hide Posts menu" setting ([92e6ea679](https://github.com/0xAnasEzz/morphe-patches/commit/92e6ea679))
* **YouTube - DeArrow:** DeArrow icon toggle may not show if using still captures ([67bac7233](https://github.com/0xAnasEzz/morphe-patches/commit/67bac7233))
* **YouTube - Disable auto feed refresh:** Home loses the background color of the server, and the feed cards blend into the page, after going back from another tab on 21.44+ ([3fa07f01c](https://github.com/0xAnasEzz/morphe-patches/commit/3fa07f01c))
* **YouTube - Captions:** Captions menu stutters while it opens ([686f8e5c5](https://github.com/0xAnasEzz/morphe-patches/commit/686f8e5c5))

### 🚀 Updated App Support

* **YouTube Music:** Add experimental support for `9.50.51` ([9582b5d3a](https://github.com/0xAnasEzz/morphe-patches/commit/9582b5d3a))
* **Reddit:** Add experimental support for `2026.50.0` ([adb6ddb50](https://github.com/0xAnasEzz/morphe-patches/commit/adb6ddb50))

## [2.6.0-dev.6.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.6.fork.1) (2026-12-08)

### ✨ New Features

* **YouTube - Hide layout components:** Add "Show 'All messages'" setting for live chat (#6103) ([7cd60c7af](https://github.com/0xAnasEzz/morphe-patches/commit/7cd60c7af))
* **Reddit:** Add `Downloads` patch (#6098) ([4d153f821](https://github.com/0xAnasEzz/morphe-patches/commit/4d153f821))
* **Settings - Credits:** Add contributor popout menu summarizing their contributions to Morphe (#6109) ([a390d55da](https://github.com/0xAnasEzz/morphe-patches/commit/a390d55da))
* **Reddit - Customize navigation bar:** Add Search button side setting (#6065) ([0229d3656](https://github.com/0xAnasEzz/morphe-patches/commit/0229d3656))

### 🐛 Bug Fixes

* **Reddit - Snap feed scrolling:** Comments of a post snap like the feed ([c61bc6eb8](https://github.com/0xAnasEzz/morphe-patches/commit/c61bc6eb8))
* **Reddit - Video playback speed:** Hide "Menu and hold to speed up" on 2026.40.0 ([a5f8660e1](https://github.com/0xAnasEzz/morphe-patches/commit/a5f8660e1))
* **Reddit - Customize navigation bar:** Selected button and its ripple do not fit a shorter glass navigation bar ([4e7769880](https://github.com/0xAnasEzz/morphe-patches/commit/4e7769880))
* **YouTube:** Stock mute button is not spaced like the other player buttons ([5adcb8fbc](https://github.com/0xAnasEzz/morphe-patches/commit/5adcb8fbc))
* **GmsCore support:** Remind users to upgrade their outdated MicroG if they previously ignored it ([bb7b63184](https://github.com/0xAnasEzz/morphe-patches/commit/bb7b63184))
* **YouTube - Theme:** Feed cards blend into the page with the app default light theme color on 21.44+ ([434b03c76](https://github.com/0xAnasEzz/morphe-patches/commit/434b03c76))
* **YouTube - Video bookmarks:** Video tapped in All bookmarks plays from the beginning instead of its bookmark ([8f57e69e6](https://github.com/0xAnasEzz/morphe-patches/commit/8f57e69e6))
* **YouTube - Miniplayer:** A video opened from a thumbnail flashes a small black box and a gray layer with the minimal miniplayer ([3f83aa7fb](https://github.com/0xAnasEzz/morphe-patches/commit/3f83aa7fb))
* **YouTube - Miniplayer:** Docked minimal bar stops above the bottom of the screen with "Hide navigation bar" ([0c518f882](https://github.com/0xAnasEzz/morphe-patches/commit/0c518f882))
* **YouTube - Mute button:** Native YouTube mute button is shown when the Morphe mute button is off ([e89c4aca1](https://github.com/0xAnasEzz/morphe-patches/commit/e89c4aca1))
* **Reddit - Snap feed scrolling:** Posts do not snap in custom feeds ([f5c374302](https://github.com/0xAnasEzz/morphe-patches/commit/f5c374302))
* **Reddit - Settings assistant:** App crashes when Gemini Nano fails to download ([28a1bd57a](https://github.com/0xAnasEzz/morphe-patches/commit/28a1bd57a))
* **YouTube - Litho filter:** Top bar and search bar of a page opened from Home, Subscriptions or the search results are behind the status bar on Android 10 and lower ([8a40de017](https://github.com/0xAnasEzz/morphe-patches/commit/8a40de017))
* **YouTube - Miniplayer:** Description, buttons and comments of a tablet in landscape cannot be tapped after the minimal miniplayer is expanded ([7983c24ed](https://github.com/0xAnasEzz/morphe-patches/commit/7983c24ed))
* **YouTube - Hide layout components:** "Hide timed reactions" does not hide the new live chat reactions button ([08f89eb0b](https://github.com/0xAnasEzz/morphe-patches/commit/08f89eb0b))
* **YouTube:** Player buttons can hide or move with the fullscreen button of another player layout ([08e113ca2](https://github.com/0xAnasEzz/morphe-patches/commit/08e113ca2))
* **YouTube - Miniplayer:** Minimal bar miniplayer stops above the bottom of the screen when the navigation bar hides while scrolling ([50d3b8581](https://github.com/0xAnasEzz/morphe-patches/commit/50d3b8581))
* **Reddit - Keep media viewer in subreddit:** Crossposted media shows posts from other subreddits ([dd11f133c](https://github.com/0xAnasEzz/morphe-patches/commit/dd11f133c))
* **Reddit - Customize navigation bar:** Search button shows over the side drawer and create chat button is behind the bar ([42fdd19f6](https://github.com/0xAnasEzz/morphe-patches/commit/42fdd19f6))
* **YouTube Music - Spoof video streams:** Change default spoof client to TV ([bd0b0bc5a](https://github.com/0xAnasEzz/morphe-patches/commit/bd0b0bc5a))

## [2.6.0-dev.4.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.4.fork.2) (2026-12-08)

### ✨ New Features

* **YouTube - Ambient mode:** Improve defaults, highlight glare, placement, and fade-in (#6085) ([7f7256470](https://github.com/0xAnasEzz/morphe-patches/commit/7f7256470))
* **YouTube - Captions:** Add custom font support (#6054) ([25074f9d6](https://github.com/0xAnasEzz/morphe-patches/commit/25074f9d6))
* **YouTube - Ghost mode:** Save Ghost mode videos to YouTube watch history (#6043) ([a8ab87f08](https://github.com/0xAnasEzz/morphe-patches/commit/a8ab87f08))
* **Settings:** Animate AI search bar (#6048) ([135ae6f29](https://github.com/0xAnasEzz/morphe-patches/commit/135ae6f29))
* **YouTube:** Add `Daily video limit` patch (#6073) ([0d769c342](https://github.com/0xAnasEzz/morphe-patches/commit/0d769c342))
* **YouTube - Hide layout components:** Add settings to hide 'Visit channel', 'Visit Community' and 'View channel' buttons (#6075) ([81be707c4](https://github.com/0xAnasEzz/morphe-patches/commit/81be707c4))

### 🔧 Improvements

* **YouTube - Ambient mode:** Speed up light computation and cut background overhead (#6084) ([0ececad2e](https://github.com/0xAnasEzz/morphe-patches/commit/0ececad2e))

### 🐛 Bug Fixes

* **YouTube - Feed view count:** View count badge of a row of a list that enters from the top is shown only once its title is shown ([5322d30f3](https://github.com/0xAnasEzz/morphe-patches/commit/5322d30f3))
* **YouTube - Navigation bar:** Remove "Disable navigation buttons without labels" setting and always show the navigation buttons with labels ([ed251671e](https://github.com/0xAnasEzz/morphe-patches/commit/ed251671e))
* **YouTube - Navigation bar:** Glass navigation bar ignores its size settings and fills the screen width at some densities ([f34add33b](https://github.com/0xAnasEzz/morphe-patches/commit/f34add33b))
* **YouTube - Disable auto feed refresh:** Search button of channel pages hidden with the wide search bar after going back to a kept page that shows a back button ([447c2d2d4](https://github.com/0xAnasEzz/morphe-patches/commit/447c2d2d4))
* **YouTube - Miniplayer:** Minimal bar miniplayer leaves an empty space above the keyboard while a snackbar is shown behind it ([fd31dca97](https://github.com/0xAnasEzz/morphe-patches/commit/fd31dca97))
* **YouTube - Translate posts:** Translate and Download image items shown in the player settings menu after a post menu ([73a68a546](https://github.com/0xAnasEzz/morphe-patches/commit/73a68a546))
* **YouTube - Navigation bar:** Empty band above the navigation bar on the search results after going back from the comments of a video ([92d2c37ce](https://github.com/0xAnasEzz/morphe-patches/commit/92d2c37ce))
* **YouTube - Ambient mode:** `Interface ambient colors` shows bands on the feed cards and stale colors on the channel tabs (#6076) ([a18d39dc1](https://github.com/0xAnasEzz/morphe-patches/commit/a18d39dc1))

## [2.6.0-dev.4.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.4.fork.1) (2026-12-07)

### ✨ New Features

* **YouTube Music - Third-party lyrics:** Add word highlight preview, separate panel/fullscreen appearance, duet vocal colors, and lyrics UI fixes (#5916) ([f1f715737](https://github.com/0xAnasEzz/morphe-patches/commit/f1f715737))
* **Reddit - Customize navigation bar:** Up-to-date presets, HarmonyOS preset and My preset (#6027) ([7221ad2c2](https://github.com/0xAnasEzz/morphe-patches/commit/7221ad2c2))
* **GmsCore support:** Open the MicroG updater to update MicroG ([f1e880007](https://github.com/0xAnasEzz/morphe-patches/commit/f1e880007))

### 🐛 Bug Fixes

* **Reddit - Customize navigation bar:** Glass blur disappears after opening a post, switching apps or hiding the bar ([adc1bdbd2](https://github.com/0xAnasEzz/morphe-patches/commit/adc1bdbd2))
* **YouTube - Disable auto feed refresh:** Fingerprints match more than one method on 20.26 and 21.46+ ([0246ee246](https://github.com/0xAnasEzz/morphe-patches/commit/0246ee246))
* **YouTube - Hide status bar:** Gradient at the top of the 'You' tab is missing ([3aa5fe7c7](https://github.com/0xAnasEzz/morphe-patches/commit/3aa5fe7c7))
* **YouTube - Shorts action buttons:** Buttons stay on screen with the clear screen on ([50616c241](https://github.com/0xAnasEzz/morphe-patches/commit/50616c241))
* **YouTube - Hide status bar:** Larger black bar above the Shorts player ([e83795719](https://github.com/0xAnasEzz/morphe-patches/commit/e83795719))
* **YouTube - Video quality:** "Open Advanced quality menu" still opening the quick quality menu ([3eee9b59a](https://github.com/0xAnasEzz/morphe-patches/commit/3eee9b59a))
* **YouTube - Captions:** Improve publisher layout and native styling (#6017) ([5b4a3e2f8](https://github.com/0xAnasEzz/morphe-patches/commit/5b4a3e2f8))
* **YouTube - Settings:** Restore missing menu icons, use more app icons ([4c82956c3](https://github.com/0xAnasEzz/morphe-patches/commit/4c82956c3))
* **YouTube Music - Jam queue sharing:** App crashes at startup with `9.49.51` ([9d5a3ee84](https://github.com/0xAnasEzz/morphe-patches/commit/9d5a3ee84))
* **YouTube Music - Settings:** Match the native settings list when menu icons are off (#6044) ([db1e5391f](https://github.com/0xAnasEzz/morphe-patches/commit/db1e5391f))
* **YouTube - Settings:** Match Morphe settings titles, dividers and icons to the app settings (#6038) ([898f6907c](https://github.com/0xAnasEzz/morphe-patches/commit/898f6907c))
* **YouTube - Ambient mode:** Enhanced Ambient mode breaks on fullscreen panels with stretched or zoomed video (#6036) ([b0b5a895f](https://github.com/0xAnasEzz/morphe-patches/commit/b0b5a895f))
* **Settings assistant:** Allow choosing the AI search model ([8b8743cf0](https://github.com/0xAnasEzz/morphe-patches/commit/8b8743cf0))
* **YouTube Music - Remember shuffle state:** Shuffle is not applied when playing from a playlist page ([5a0e0b7bc](https://github.com/0xAnasEzz/morphe-patches/commit/5a0e0b7bc))
* **YouTube - Shorts action buttons:** Download button still shows when the patch is excluded ([492e4fda9](https://github.com/0xAnasEzz/morphe-patches/commit/492e4fda9))

## [2.6.0-dev.2.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.2.fork.3) (2026-12-07)

### ✨ New Features

* **YouTube:** Add `Video bookmarks` patch (#5917) ([b9dfc375a](https://github.com/0xAnasEzz/morphe-patches/commit/b9dfc375a))

### 🐛 Bug Fixes

* **Settings assistant:** Show what AI model is active in the ai search setting summary ([e407c7d9c](https://github.com/0xAnasEzz/morphe-patches/commit/e407c7d9c))
* **YouTube - Hold gesture:** Keep the speed badge at the same height in landscape (#5969) ([2242c286e](https://github.com/0xAnasEzz/morphe-patches/commit/2242c286e))
* **YouTube - Captions:** Fix caption visibility and language restoration (#5945) ([878592fbc](https://github.com/0xAnasEzz/morphe-patches/commit/878592fbc))
* **YouTube Music - Third-party lyrics:** Provider compliance, Thai fix (#5757) ([ce4ec18a7](https://github.com/0xAnasEzz/morphe-patches/commit/ce4ec18a7))

### 🚀 Updated App Support

* **YouTube Music:** Add experimental support for `9.49.51` ([8f2564a71](https://github.com/0xAnasEzz/morphe-patches/commit/8f2564a71))

## [2.6.0-dev.2.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.2.fork.2) (2026-12-06)

### ✨ New Features

* **YouTube Music - Animated artwork:** Add Yandex Music animated artwork (#6001) ([5993c2f1b](https://github.com/0xAnasEzz/morphe-patches/commit/5993c2f1b))

### 🐛 Bug Fixes

* **YouTube:** "Search bar was not closed" error when search results are kept hidden under another page ([0353d65d7](https://github.com/0xAnasEzz/morphe-patches/commit/0353d65d7))
* **YouTube Music - Animated artwork:** Add artwork brightness setting, add embedded webview login (#5984) ([ef38f14cd](https://github.com/0xAnasEzz/morphe-patches/commit/ef38f14cd))

## [2.6.0-dev.2.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.2.fork.1) (2026-12-06)

### ✨ New Features

* **YouTube - Ambient mode:** Add `Interface ambient colors` setting (#5968) ([1c8cdf603](https://github.com/0xAnasEzz/morphe-patches/commit/1c8cdf603))
* **YouTube:** Add `Disable post history` patch (#5950) ([7d2d067e2](https://github.com/0xAnasEzz/morphe-patches/commit/7d2d067e2))
* Replace the remaining system dialogs with Morphe dialogs ([f6a8ac792](https://github.com/0xAnasEzz/morphe-patches/commit/f6a8ac792))
* **Settings:** Use Morphe dialogs for caption languages and lists ([baa68810e](https://github.com/0xAnasEzz/morphe-patches/commit/baa68810e))
* **YouTube / YT Music / Reddit:** Add `Settings assistant` patch (#5927) ([33166ebf9](https://github.com/0xAnasEzz/morphe-patches/commit/33166ebf9))

### 🐛 Bug Fixes

* **YouTube Music - Smart Loudness Control:** Restore original Song Volume Boost behavior (#5967) ([10ca78871](https://github.com/0xAnasEzz/morphe-patches/commit/10ca78871))
* **Settings assistant:** Show AI search results without pressing enter on the keyboard ([e17b2cbb2](https://github.com/0xAnasEzz/morphe-patches/commit/e17b2cbb2))
* **YouTube - Captions:** Shorts menus crash with app builds missing the chapter string ([3ea0fadc9](https://github.com/0xAnasEzz/morphe-patches/commit/3ea0fadc9))
* **YouTube - Captions:** "Customize captions" crashes with root installs ([393eae4ac](https://github.com/0xAnasEzz/morphe-patches/commit/393eae4ac))
* **YouTube - Settings:** Match the native spacing under section titles ([98fb3581d](https://github.com/0xAnasEzz/morphe-patches/commit/98fb3581d))
* **YouTube Music - Lyrics:** Fix AI reasoning effort selector, timeouts, and error feedback (#5960) ([2b049db83](https://github.com/0xAnasEzz/morphe-patches/commit/2b049db83))
* **YouTube - Hide layout components:** "Hide members-only videos" hides all videos of the Downloads list when offline ([64b10b90f](https://github.com/0xAnasEzz/morphe-patches/commit/64b10b90f))
* Lay out Morphe text right to left in right to left languages ([60859d55a](https://github.com/0xAnasEzz/morphe-patches/commit/60859d55a))
* **Reddit - Navigation bar:** Shortcut selection, button sizes and profile button long press ([6ed8dd1a9](https://github.com/0xAnasEzz/morphe-patches/commit/6ed8dd1a9))
* **YouTube Music - Remember shuffle state:** "Play next" or "Add to queue" reshuffles the queue (#5944) ([8b1dceb4d](https://github.com/0xAnasEzz/morphe-patches/commit/8b1dceb4d))
* **Settings:** Color the status bar under the scrolled contributors header ([3d432993a](https://github.com/0xAnasEzz/morphe-patches/commit/3d432993a))

### 🚀 Updated App Support

* **YouTube:** Add experimental support for `21.49.124` ([82a7124bc](https://github.com/0xAnasEzz/morphe-patches/commit/82a7124bc))

## [2.6.0-dev.1.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.1.fork.3) (2026-12-06)

### ✨ New Features

* **YouTube - Ambient mode:** Add `Shorts ambient mode` setting (#5946) ([426d58daf](https://github.com/0xAnasEzz/morphe-patches/commit/426d58daf))

### 🐛 Bug Fixes

* **YouTube - Navigation bar:** Channel list of the subscriptions on tablets ends above the navigation bar, leaving an empty band beside it ([ac23f9aa4](https://github.com/0xAnasEzz/morphe-patches/commit/ac23f9aa4))
* **YouTube - Theme:** Status bar is dimmed with translucent black above the top bar of the home feed ([98fe55ced](https://github.com/0xAnasEzz/morphe-patches/commit/98fe55ced))
* **YouTube - Disable auto feed refresh:** Buttons, progress bar and time of the feed autoplay stay above the Shorts player ([1d4ba21e6](https://github.com/0xAnasEzz/morphe-patches/commit/1d4ba21e6))
* **YouTube - Ghost mode:** Save button of the Shorts player opens the account switcher instead of saving the video ([41fb3c1f6](https://github.com/0xAnasEzz/morphe-patches/commit/41fb3c1f6))
* **YouTube - Navigation bar:** Feed stops above the glass navigation bar after closing the comments and the player ([35625ce1f](https://github.com/0xAnasEzz/morphe-patches/commit/35625ce1f))
* **YouTube - Disable auto feed refresh:** Search button of the wide search bar stays when going back to a kept page ([3874790cf](https://github.com/0xAnasEzz/morphe-patches/commit/3874790cf))
* **Spoof video streams:** Web client streams are never attested ([d438fb42d](https://github.com/0xAnasEzz/morphe-patches/commit/d438fb42d))

## [2.6.0-dev.1.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.1.fork.2) (2026-12-06)

### 🐛 Bug Fixes

* **YouTube - Litho filter:** Hidden elements whose root is a template leave a gap in the feed (#5947) ([ca763b40a](https://github.com/0xAnasEzz/morphe-patches/commit/ca763b40a))
* **Reddit - Hide navigation buttons:** "Brand button style not found" toast on 2026.49.0 ([ebf8c08ad](https://github.com/0xAnasEzz/morphe-patches/commit/ebf8c08ad))

## [2.6.0-dev.1.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.6.0-dev.1.fork.1) (2026-12-05)

### ✨ New Features

* **Reddit - See-through status bar:** Add option to turn off the status bar fade (#5930) ([0e58dd41c](https://github.com/0xAnasEzz/morphe-patches/commit/0e58dd41c))
* **YouTube Music - Animated artwork:** Add Spotify animated background setting (#5858) ([876d101dd](https://github.com/0xAnasEzz/morphe-patches/commit/876d101dd))
* **Reddit - Hide navigation buttons:** Saved shortcut that opens your profile's Saved tab (#5924) ([eb9f67e8d](https://github.com/0xAnasEzz/morphe-patches/commit/eb9f67e8d))
* **Reddit:** Add `Snap feed scrolling` patch (#5902) ([44933fe31](https://github.com/0xAnasEzz/morphe-patches/commit/44933fe31))
* **Reddit - Glass navigation bar:** Add Shine, Readability, Grain, Refraction and Sliding selection (#5907) ([4aae9d7ea](https://github.com/0xAnasEzz/morphe-patches/commit/4aae9d7ea))
* **YouTube - Hide layout components:** Choose where to hide community posts ([cb075ed79](https://github.com/0xAnasEzz/morphe-patches/commit/cb075ed79))
* **YouTube Music - SoundProof:** Add artist whitelist (#5886) ([520133408](https://github.com/0xAnasEzz/morphe-patches/commit/520133408))
* **YouTube Music - Scrobbling:** Add ListenBrainz "Server URL" setting (#5880) ([e9f513360](https://github.com/0xAnasEzz/morphe-patches/commit/e9f513360))
* **YouTube Music - Smart Loudness Control:** Add Song Volume Boost (#5825) ([361862df0](https://github.com/0xAnasEzz/morphe-patches/commit/361862df0))
* **YouTube Music:** Add option to merge glass miniplayer and navigation bar (#5893) ([ffed06e34](https://github.com/0xAnasEzz/morphe-patches/commit/ffed06e34))
* **YouTube Music:** Add `Smart Downloads` patch (#5782) ([99486f695](https://github.com/0xAnasEzz/morphe-patches/commit/99486f695))
* **YouTube - Hide layout components:** Add unwatched video filter (#5896) ([8bd9d5683](https://github.com/0xAnasEzz/morphe-patches/commit/8bd9d5683))
* **YouTube - Force animations:** Fade and zoom the floating menus in and out when the animations are always on ([57e255963](https://github.com/0xAnasEzz/morphe-patches/commit/57e255963))
* **Reddit:** Add `Hide exit hint` patch (#5841) ([55a0af2c2](https://github.com/0xAnasEzz/morphe-patches/commit/55a0af2c2))
* **YouTube - Captions:** Add ASS/SSA support for NekoCap (#5860) ([aac80a742](https://github.com/0xAnasEzz/morphe-patches/commit/aac80a742))

### 🐛 Bug Fixes

* **YouTube - Captions:** Prioritize existing subtitles over auto-translation (#5928) ([a88101933](https://github.com/0xAnasEzz/morphe-patches/commit/a88101933))
* **YouTube - Settings:** Morphe section titles use a different font than the YouTube settings on 21.45+ (#5904) ([0e1c73137](https://github.com/0xAnasEzz/morphe-patches/commit/0e1c73137))
* **YouTube - Mark as watched:** Video stays near its start in Continue watching (#5925) ([821117776](https://github.com/0xAnasEzz/morphe-patches/commit/821117776))
* **Reddit - Customize navigation bar:** Search button stays hidden after closing a Reddit link (#5926) ([6befde02f](https://github.com/0xAnasEzz/morphe-patches/commit/6befde02f))
* **YouTube - Hide layout components:** "Sanitize video subtitle" does not hide the 'AI' label ([5ca482736](https://github.com/0xAnasEzz/morphe-patches/commit/5ca482736))
* **Spoof video streams:** Web client pages name the phone instead of the computer of their user agent ([ef3692fee](https://github.com/0xAnasEzz/morphe-patches/commit/ef3692fee))
* **Reddit - Tablet grid feed:** App crashes on tablets when the feed opens (#5923) ([1e8412443](https://github.com/0xAnasEzz/morphe-patches/commit/1e8412443))
* **YouTube Music - Crossfade:** Pause no longer fades out after a song crossfades into the next one (#5883) ([0cddc67f5](https://github.com/0xAnasEzz/morphe-patches/commit/0cddc67f5))
* **YouTube - Disable auto feed refresh:** Tabs of the previous page stay on Home in older app versions ([f7dc56b80](https://github.com/0xAnasEzz/morphe-patches/commit/f7dc56b80))
* **YouTube - Disable auto feed refresh:** Toolbar buttons and tabs of the previous page stay when going back to a kept page ([71146a5d4](https://github.com/0xAnasEzz/morphe-patches/commit/71146a5d4))
* **YouTube / YouTube Music - Glass menus:** Error logged on Samsung devices without the window blur flag ([8455ea459](https://github.com/0xAnasEzz/morphe-patches/commit/8455ea459))
* **Spoof video streams:** Web client pages fail before the server attests their playback ([c09f1a0e2](https://github.com/0xAnasEzz/morphe-patches/commit/c09f1a0e2))
* **Settings:** Show a message if exporting the settings to the clipboard and the settings are over 20k characters ([651635d97](https://github.com/0xAnasEzz/morphe-patches/commit/651635d97))
* **Spoof video streams:** Keep the website page whose streams the server attests ([7581963b6](https://github.com/0xAnasEzz/morphe-patches/commit/7581963b6))
* **YouTube - Theme:** Gradient at the top of the 'You' tab is hidden behind the top bar ([ed6e13792](https://github.com/0xAnasEzz/morphe-patches/commit/ed6e13792))
* **Spoof video streams:** Web client falls back to the next client on slow devices ([a9f152510](https://github.com/0xAnasEzz/morphe-patches/commit/a9f152510))
* **YouTube - Litho filter:** Supersede the scroll position restore of the search results and feeds by keeping their pages when going back to them ([e6a45ad0b](https://github.com/0xAnasEzz/morphe-patches/commit/e6a45ad0b))
* **YouTube - Disable layout updates:** Related videos overlay covers the seekbar in fullscreen also when layout updates are not disabled ([82a820afd](https://github.com/0xAnasEzz/morphe-patches/commit/82a820afd))
* **YouTube - Theme:** Previous page shows through the top bar and the tabs bar of a channel page while the channel page opens ([adf339284](https://github.com/0xAnasEzz/morphe-patches/commit/adf339284))
* **YouTube - Miniplayer:** Video behind the minimal miniplayer follows the finger when the page is touched while the player is still sliding down to it ([ecfbbd7fd](https://github.com/0xAnasEzz/morphe-patches/commit/ecfbbd7fd))
* **Spoof video streams:** Web client opens another page when the server does not attest a page ([29a3e8064](https://github.com/0xAnasEzz/morphe-patches/commit/29a3e8064))
* **Reddit:** App crashes opening a community, settings and three-dot menu do not open, glass navigation bar search button disappears and notification badge is cut off (#5873) ([cd79aacff](https://github.com/0xAnasEzz/morphe-patches/commit/cd79aacff))
* **YouTube - Litho filter:** Filtered feed items sometimes leave a gap twice as tall as the spacing between items (#5877) ([397dddc71](https://github.com/0xAnasEzz/morphe-patches/commit/397dddc71))
* **YouTube - Disable layout updates:** Related videos overlay covers the seekbar in fullscreen ([9c0dc817c](https://github.com/0xAnasEzz/morphe-patches/commit/9c0dc817c))
* **YouTube - Downloads:** Saving a video fails on 21.35, and the audio of a saved Short is not in the video file ([f6e931a1f](https://github.com/0xAnasEzz/morphe-patches/commit/f6e931a1f))
* **YouTube:** Search bar is not focused when the app is opened from the Search shortcut (#5895) ([69a294c31](https://github.com/0xAnasEzz/morphe-patches/commit/69a294c31))
* **YouTube - Navigation bar:** App crashes at launch when YouTube chooses the toolbar Companion button ([22f688f08](https://github.com/0xAnasEzz/morphe-patches/commit/22f688f08))
* **YouTube - Captions:** App crashes on Android 8 and 9 when captions are laid out in the miniplayer or with a custom position, and in the caption appearance screen ([a5e10ce78](https://github.com/0xAnasEzz/morphe-patches/commit/a5e10ce78))
* **YouTube - Navigation bar:** Glass navigation bar skips frames while it slides back in after the search ([c81e5bdbb](https://github.com/0xAnasEzz/morphe-patches/commit/c81e5bdbb))
* **YouTube - Settings:** Remove extra space above the section divider ([2a4f5799c](https://github.com/0xAnasEzz/morphe-patches/commit/2a4f5799c))
* **Reddit - Post side panel:** Full-screen reply editor opens behind the post bottom sheet or side panel (#5842) ([67ca8589d](https://github.com/0xAnasEzz/morphe-patches/commit/67ca8589d))
* **Spoof video streams:** Try other ways to ask for no ads before the Web and Mobile Web clients play with ads ([76fbd211a](https://github.com/0xAnasEzz/morphe-patches/commit/76fbd211a))
* **Spoof video streams:** Web and Mobile Web clients fall back to the next client when the server refuses or ignores the request for no ads ([ce2067133](https://github.com/0xAnasEzz/morphe-patches/commit/ce2067133))
* **YouTube - Hide layout components:** Hide the 'Members-only' videos shelf of the channel home tab ([f3b705a4e](https://github.com/0xAnasEzz/morphe-patches/commit/f3b705a4e))

## [2.5.0-fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-fork.1) (2026-12-04)

### ✨ New Features

* **YouTube - Hide ads:** Hide YouTube Premium promotions in the Shorts player ([935cf8d4b](https://github.com/0xAnasEzz/morphe-patches/commit/935cf8d4b))
* **Reddit - Settings:** Add Morphe settings name setting (#5840) ([37e9e9bb9](https://github.com/0xAnasEzz/morphe-patches/commit/37e9e9bb9))
* **YouTube - Captions:** Improve caption languages, playback, formatting and customization (#5788) ([bcfc81b99](https://github.com/0xAnasEzz/morphe-patches/commit/bcfc81b99))
* **YouTube Music - Remember video quality:** Add "Modern quality menu" setting (#5843) ([7c8d0cc06](https://github.com/0xAnasEzz/morphe-patches/commit/7c8d0cc06))
* **Reddit - Custom Feeds sidebar row:** Show Custom Feeds as a collapsible section with your custom feeds (#5808) ([6f1f1488a](https://github.com/0xAnasEzz/morphe-patches/commit/6f1f1488a))
* **Reddit:** Add "Collapsed page headers" patch (#5804) ([0da578edd](https://github.com/0xAnasEzz/morphe-patches/commit/0da578edd))
* **Reddit:** Add `Volume key navigation` patch (#5805) ([a0ae10175](https://github.com/0xAnasEzz/morphe-patches/commit/a0ae10175))
* **Reddit:** Add option to open posts in a bottom sheet, and open the profile from the top bar profile button over the current tab (#5803) ([374eeabfb](https://github.com/0xAnasEzz/morphe-patches/commit/374eeabfb))

### 🔧 Improvements

* Reduce the patches file size (#5826) ([e066373fd](https://github.com/0xAnasEzz/morphe-patches/commit/e066373fd))

### 🐛 Bug Fixes

* **YouTube - Feed card layout:** "Default" gives the cards of a newer A/B test the avatar glow instead of removing their blurred background, as the fade of the stock app ([bd2d77548](https://github.com/0xAnasEzz/morphe-patches/commit/bd2d77548))
* **YouTube - Custom font:** Apply the custom font to text with font variation settings and text without a typeface ([9d5eb21ca](https://github.com/0xAnasEzz/morphe-patches/commit/9d5eb21ca))
* **YouTube - Shorts action buttons:** Buttons are hidden when the stock action buttons are hidden ([01a086de4](https://github.com/0xAnasEzz/morphe-patches/commit/01a086de4))
* **YouTube - Disable auto feed refresh:** Keep the watch history under the Shorts player with the pane navigator for recommended versions (#5857) ([4feeed966](https://github.com/0xAnasEzz/morphe-patches/commit/4feeed966))
* **YouTube - Miniplayer:** Progress bar of the minimal miniplayer appears at once instead of fading in when the player is minimized ([d8882a6c1](https://github.com/0xAnasEzz/morphe-patches/commit/d8882a6c1))
* **YouTube - Shorts action buttons:** Buttons grow or disappear after liking a Short with a like animation ([b45011d07](https://github.com/0xAnasEzz/morphe-patches/commit/b45011d07))
* **YouTube:** Feed thumbnail like count overlaps the duration on the rows of a playlist (#5852) ([38f3795b4](https://github.com/0xAnasEzz/morphe-patches/commit/38f3795b4))
* **YouTube Music - Play album songs:** Tracks after the 25th of an album play the first track instead (#5848) ([a31fa19cc](https://github.com/0xAnasEzz/morphe-patches/commit/a31fa19cc))
* **YouTube - GmsCore support:** Prevent duplicate Cast routes from Google Play services (#5844) ([dcce991b9](https://github.com/0xAnasEzz/morphe-patches/commit/dcce991b9))
* **Reddit - Tablet grid feed:** Community header does not expand again when scrolling back to the top (#5810) ([a6cabee99](https://github.com/0xAnasEzz/morphe-patches/commit/a6cabee99))

## [2.5.0-dev.12.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.12.fork.1) (2026-12-04)

### ✨ New Features

* **YouTube - Captions:** Long press the Copy transcript button to change one copy (#5784) ([4f214e4ba](https://github.com/0xAnasEzz/morphe-patches/commit/4f214e4ba))
* **YouTube - Captions:** Add "Include chapters" setting to Copy transcript (#5783) ([69f637c52](https://github.com/0xAnasEzz/morphe-patches/commit/69f637c52))
* **YouTube, YouTube Music - Settings:** Add "Show search bar in settings" setting (#5787) ([1bab6e377](https://github.com/0xAnasEzz/morphe-patches/commit/1bab6e377))
* **YouTube - Hide layout components:** Add "Hide 'Members only' videos" setting (#5781) ([8820f93db](https://github.com/0xAnasEzz/morphe-patches/commit/8820f93db))
* **YouTube Music - Hide layout components:** Add "Hide 'Ask for music' shelf" setting ([c38888f13](https://github.com/0xAnasEzz/morphe-patches/commit/c38888f13))

### 🐛 Bug Fixes

* **Spoof video streams:** Videos of the Web and Mobile Web clients do not play on 21.46+ when the server makes the media requests native ([a34f78bda](https://github.com/0xAnasEzz/morphe-patches/commit/a34f78bda))
* **YouTube - Miniplayer:** Video of the glass minimal miniplayer shrinks at once when the player is dragged down to the bar ([a8c3ee2b9](https://github.com/0xAnasEzz/morphe-patches/commit/a8c3ee2b9))
* **Spoof video streams:** Videos do not play and "Failed to compile playerJs" is shown when QuackJS does not support the player ([083541608](https://github.com/0xAnasEzz/morphe-patches/commit/083541608))
* **YouTube:** Onscreen keyboard covers the text field of a direct messages conversation ([602bc607b](https://github.com/0xAnasEzz/morphe-patches/commit/602bc607b))
* **YouTube - Hide layout components:** Downloaded videos cannot be deleted and the download button keeps loading when the download item is hidden in the feed flyout menu ([f997d0222](https://github.com/0xAnasEzz/morphe-patches/commit/f997d0222))
* **YouTube - Hide ads:** Empty bar of the hidden product shelf is shown again in the player when an A/B test skips the timely shelf id check ([8b9fd54f7](https://github.com/0xAnasEzz/morphe-patches/commit/8b9fd54f7))
* **YouTube:** App crashes with "Align items must have an identifier value" when the server sends feed elements styled with CSS (#5799) ([cf58be184](https://github.com/0xAnasEzz/morphe-patches/commit/cf58be184))
* **YouTube - Miniplayer:** Video behind the minimal miniplayer follows the finger when the bar is touched while the player is still sliding down to it ([1aafc4932](https://github.com/0xAnasEzz/morphe-patches/commit/1aafc4932))
* **YouTube - Feed video actions:** Watch later and queue buttons are drawn at the top of the news and movies shelves instead of on their video cards ([7502c35df](https://github.com/0xAnasEzz/morphe-patches/commit/7502c35df))
* **YouTube - Theme:** Change the colors of the gradients only in the description panel, so the gradients elsewhere keep the colors of the cards they are in ([8142d63f3](https://github.com/0xAnasEzz/morphe-patches/commit/8142d63f3))
* **YouTube - Miniplayer:** Miniplayer stays in the middle of the screen after the keyboard closes with "Disable miniplayer moving on scroll" ([38280eb53](https://github.com/0xAnasEzz/morphe-patches/commit/38280eb53))
* **YouTube - Disable auto feed refresh:** Block refresh only for Home, Subscriptions and History pages (#5774) ([7aa1dec7c](https://github.com/0xAnasEzz/morphe-patches/commit/7aa1dec7c))
* **YouTube - Video quality:** "Open Advanced quality menu" opens the old quality list instead of the modern one, also on Shorts (#5796) ([6e7d05782](https://github.com/0xAnasEzz/morphe-patches/commit/6e7d05782))
* **YouTube - Captions:** Copy transcript button is after the menu button of the transcript panel, and is not greyed out in the Shorts menus without captions (#5778) ([01f9c2008](https://github.com/0xAnasEzz/morphe-patches/commit/01f9c2008))
* **YouTube - Captions:** Copy transcript copies another language than the transcript panel, such as Arabic (#5770) ([520c670d9](https://github.com/0xAnasEzz/morphe-patches/commit/520c670d9))
* **YouTube - Theme:** Gradient over the blurred avatar at the bottom of the feed cards has the background color instead of the color of the cards ([bd67f4159](https://github.com/0xAnasEzz/morphe-patches/commit/bd67f4159))
* **YouTube - Miniplayer:** App stops answering touches when the minimal miniplayer is tapped while the player is still sliding down to the bar ([51cdcd0a9](https://github.com/0xAnasEzz/morphe-patches/commit/51cdcd0a9))
* **YouTube - Miniplayer:** Keep the miniplayer at the bottom corner when the navigation bar hides while it is still moving with "Disable miniplayer moving on scroll" ([e5c818b5b](https://github.com/0xAnasEzz/morphe-patches/commit/e5c818b5b))
* **YouTube - Theme:** Fade at the end of the collapsed description shows as a band with a theme color or Enhanced ambient mode, instead of being removed ([a8f3474cb](https://github.com/0xAnasEzz/morphe-patches/commit/a8f3474cb))
* **YouTube Music - Third-party lyrics:** Align the lyrics service summary and keep the dragged row under the finger ([a8752d5fa](https://github.com/0xAnasEzz/morphe-patches/commit/a8752d5fa))

### 🚀 Updated App Support

* **Reddit:** Add experimental support for `2026.49.0` ([18a209a82](https://github.com/0xAnasEzz/morphe-patches/commit/18a209a82))

## [2.5.0-dev.11.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.11.fork.1) (2026-12-03)

### ✨ New Features

* **YouTube Music:** Add `Smart Loudness Control` patch (#5768) ([2fecd0122](https://github.com/0xAnasEzz/morphe-patches/commit/2fecd0122))
* **YouTube Music:** Add `No automatic mix` patch (#5712) ([1b6574e09](https://github.com/0xAnasEzz/morphe-patches/commit/1b6574e09))
* **YouTube:** Mark as watched from the menus of feed videos, and mark in-app downloads as watched (#5754) ([ced778eb2](https://github.com/0xAnasEzz/morphe-patches/commit/ced778eb2))
* **YouTube, YouTube Music - Settings:** Group the settings into sections (#5751) ([8aaa11ef6](https://github.com/0xAnasEzz/morphe-patches/commit/8aaa11ef6))
* **Reddit - Post quick buttons:** Choose the actions of the two buttons right of the comment button (#5758) ([ccb3d5421](https://github.com/0xAnasEzz/morphe-patches/commit/ccb3d5421))
* **YouTube - Restore old video action bar:** Add "Show full video title" option (#5730) ([a9b192542](https://github.com/0xAnasEzz/morphe-patches/commit/a9b192542))
* **Reddit - Customize post layout:** Add options to hide the username, avatar, subreddit icon, mod badge and header of feed posts (#5693) ([d8356f2e6](https://github.com/0xAnasEzz/morphe-patches/commit/d8356f2e6))
* **YouTube Music - Enable audio/video switch:** Add optional background audio/video search (#5607) ([c2b7bd978](https://github.com/0xAnasEzz/morphe-patches/commit/c2b7bd978))
* **YouTube - Downloads:** Preferred audio language of in-app downloads (#5664) ([e2b4abead](https://github.com/0xAnasEzz/morphe-patches/commit/e2b4abead))
* **YouTube - Miniplayer:** Minimal miniplayer contents fade in while the player is dragged ([b162b361a](https://github.com/0xAnasEzz/morphe-patches/commit/b162b361a))
* **Spoof video streams:** Add scriptlets for the JavaScript engine and for the website page of the Web clients ([28af243dd](https://github.com/0xAnasEzz/morphe-patches/commit/28af243dd))
* **YouTube Music - Open other music player links:** Open Apple Music and Deezer links (#5713) ([e2be67e9a](https://github.com/0xAnasEzz/morphe-patches/commit/e2be67e9a))
* **Reddit - Theme:** Add wallpaper colors, Material You color strength and more accent colors (#5717) ([75b7fe6a7](https://github.com/0xAnasEzz/morphe-patches/commit/75b7fe6a7))
* **Reddit - Customize navigation bar:** Search button, Home tabs and selected button pill on tablets (#5716) ([d80a86d4f](https://github.com/0xAnasEzz/morphe-patches/commit/d80a86d4f))

### 🐛 Bug Fixes

* **YouTube Music - Hide layout components:** "Hide New button" does not hide the button after scrolling in the Library tab ([22954a651](https://github.com/0xAnasEzz/morphe-patches/commit/22954a651))
* **YouTube Music - Hide layout components:** "Hide filter bar" leaves an empty space after pull to refresh ([9d8f278bb](https://github.com/0xAnasEzz/morphe-patches/commit/9d8f278bb))
* **YouTube:** Glass blur flickers in miniplayer when opening flyout menus (#5777) ([9dfee2ced](https://github.com/0xAnasEzz/morphe-patches/commit/9dfee2ced))
* **YouTube - Hide layout components:** "Hide 'Show more' button" does not hide the button in the search results with some A/B tests ([f99795e49](https://github.com/0xAnasEzz/morphe-patches/commit/f99795e49))
* **YouTube:** Rounded corners of the images with a gradient, such as the blurred avatar background of the feed cards, show a light arc (#5776) ([e53eab598](https://github.com/0xAnasEzz/morphe-patches/commit/e53eab598))
* **Reddit - NSFW:** Fix patching Reddit 2026.47.0 and newer ([6cbaeb158](https://github.com/0xAnasEzz/morphe-patches/commit/6cbaeb158))
* **YouTube - Miniplayer:** Contents of the minimal miniplayer stay hidden behind the video after YouTube reorders the watch page ([0a35ab3fc](https://github.com/0xAnasEzz/morphe-patches/commit/0a35ab3fc))
* **YouTube - Playback speed:** Do not show the tap and hold speed twice in downloaded videos played after an online video ([cd1953e15](https://github.com/0xAnasEzz/morphe-patches/commit/cd1953e15))
* **YouTube - Miniplayer:** Keep the miniplayer at the bottom corner when the navigation bar hides with "Disable miniplayer moving on scroll" ([e800c9084](https://github.com/0xAnasEzz/morphe-patches/commit/e800c9084))
* **YouTube - Disable auto feed refresh:** Do not delay the reload of pages that are always reloaded, such as the watch history ([9eeafdcd3](https://github.com/0xAnasEzz/morphe-patches/commit/9eeafdcd3))
* **YouTube - Downloads:** Do not show "Export to device" for videos removed from the downloads ([ac732866f](https://github.com/0xAnasEzz/morphe-patches/commit/ac732866f))
* **YouTube - Miniplayer:** Let the minimal miniplayer follow the drag all the way to the bar ([a9eaf0dda](https://github.com/0xAnasEzz/morphe-patches/commit/a9eaf0dda))
* **YouTube - Miniplayer:** Title and channel of the minimal miniplayer can disappear once the player has settled in the bar ([78686f10d](https://github.com/0xAnasEzz/morphe-patches/commit/78686f10d))
* **YouTube Music - Glass miniplayer:** Hide text-fade scrim, keep swipe artwork rounded, and prevent text overlap (#5759) ([04996ac3e](https://github.com/0xAnasEzz/morphe-patches/commit/04996ac3e))
* **YouTube:** Background audio is muted on Android 17 when the app goes to the background ([611d078c6](https://github.com/0xAnasEzz/morphe-patches/commit/611d078c6))
* **YouTube - Video quality:** Some Shorts play with only one quality and the quality menu does not open, when YouTube saved an offline copy of them by itself (#5744) ([870a11037](https://github.com/0xAnasEzz/morphe-patches/commit/870a11037))
* **Spoof video streams:** Start the first video of the Web and Mobile Web clients sooner ([1149ee36b](https://github.com/0xAnasEzz/morphe-patches/commit/1149ee36b))
* **YouTube - Miniplayer:** Video of the glass minimal miniplayer loses its rounded corners once the player is dragged down to the bar ([23f07101b](https://github.com/0xAnasEzz/morphe-patches/commit/23f07101b))
* **YouTube - Seekbar:** Smooth seekbar thumb jumps past the new time for a moment when it is dragged forward ([34b7d855f](https://github.com/0xAnasEzz/morphe-patches/commit/34b7d855f))
* **YouTube:** Skip Cast initialization when the controller service is missing (#5743) ([25fff9879](https://github.com/0xAnasEzz/morphe-patches/commit/25fff9879))
* **YouTube - Advanced quality menu:** List of the qualities is as wide as the screen when the screen rotates to landscape while the list is open ([8b74c0a11](https://github.com/0xAnasEzz/morphe-patches/commit/8b74c0a11))
* **YouTube - Restore original titles:** Titles stay loading for the whole pause of the requests after too many requests, up to 10 minutes ([4c5939032](https://github.com/0xAnasEzz/morphe-patches/commit/4c5939032))
* **YouTube - Restore original titles:** The minimal miniplayer and the fullscreen overlay can show the title of the previous video, when its title is fetched while the title of the new video is loading ([857b5119a](https://github.com/0xAnasEzz/morphe-patches/commit/857b5119a))
* **YouTube - Captions:** App crashes at startup, as a getter of the caption tracks fails to verify when it returns null ([eb99272c4](https://github.com/0xAnasEzz/morphe-patches/commit/eb99272c4))
* **YouTube - Restore old video action bar:** "Classic Two-Rows" has no channel row after the app dropped the version of the channel bar found before ([0397d21b6](https://github.com/0xAnasEzz/morphe-patches/commit/0397d21b6))
* **YouTube - Restore original titles:** Titles that failed to fetch stay loading for up to two minutes, as they are fetched again every 30 seconds ([2f42c90ce](https://github.com/0xAnasEzz/morphe-patches/commit/2f42c90ce))
* **YouTube - Miniplayer:** Glass minimal miniplayer appears only once the player is minimized, instead of following the video while the player is dragged ([bd962fb68](https://github.com/0xAnasEzz/morphe-patches/commit/bd962fb68))
* **Reddit - Customize navigation bar:** Label beside icon widens the previously selected button after switching tabs (#5725) ([fe8818173](https://github.com/0xAnasEzz/morphe-patches/commit/fe8818173))

### 🚀 Updated App Support

* **YouTube Music:** Add support for `9.35.54` ([ceee1270e](https://github.com/0xAnasEzz/morphe-patches/commit/ceee1270e))
* **YouTube:** Add support for `21.35.448` ([bdcd2db53](https://github.com/0xAnasEzz/morphe-patches/commit/bdcd2db53))

## [2.5.0-dev.9.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.9.fork.2) (2026-12-02)

### 🐛 Bug Fixes

* **YouTube - Translate live chat:** New messages are not translated while a translation request is slow, such as on a slow connection ([82faae3d3](https://github.com/0xAnasEzz/morphe-patches/commit/82faae3d3))
* **YouTube - Advanced quality menu:** List of the qualities is as wide as the screen in landscape, instead of as wide as the player menu ([43f94de10](https://github.com/0xAnasEzz/morphe-patches/commit/43f94de10))
* **YouTube - Video quality:** Some Shorts do not play, or play with only one quality and no quality menu, such as Shorts whose 1080p and 720p formats are 1078x1920 and 718x1280 ([2ff279c89](https://github.com/0xAnasEzz/morphe-patches/commit/2ff279c89))
* **YouTube - Playlist improvements:** Playlist below the player is opened with the round button also on the accounts that do not have it, such as on YouTube 21.30 ([94d54bd35](https://github.com/0xAnasEzz/morphe-patches/commit/94d54bd35))
* **YouTube - Hide layout components:** "Disable collapsing of replies" does not ask to restart the app when it is changed ([988a8ca4b](https://github.com/0xAnasEzz/morphe-patches/commit/988a8ca4b))

## [2.5.0-dev.9.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.9.fork.1) (2026-12-02)

### ✨ New Features

* **Reddit:** Add "Permanent NSFW disabling" and "Fix NSFW warnings and unintended reveals" functionalities (#4869) ([697ac6110](https://github.com/0xAnasEzz/morphe-patches/commit/697ac6110))
* **Reddit - Download location:** Add {index} token to download file name pattern (#5709) ([b7d7fec8c](https://github.com/0xAnasEzz/morphe-patches/commit/b7d7fec8c))
* **Reddit - Navigation bar:** Highlight the Favorite subreddit and Custom feed shortcuts while their page is open (#5703) ([0b299a848](https://github.com/0xAnasEzz/morphe-patches/commit/0b299a848))
* **Reddit:** Add `Video picture-in-picture` patch (#5699) ([064565c02](https://github.com/0xAnasEzz/morphe-patches/commit/064565c02))
* **Reddit:** Add `Swipe on bottom bar to hide or pin` patch (#5702) ([c19783d1c](https://github.com/0xAnasEzz/morphe-patches/commit/c19783d1c))
* Enable glass blur on Android 12 and 13 (#5688) ([78f3164db](https://github.com/0xAnasEzz/morphe-patches/commit/78f3164db))
* **YouTube - Miniplayer:** Add edge snap, fling projection, and disable auto-move on scroll (#5673) ([8d750b05c](https://github.com/0xAnasEzz/morphe-patches/commit/8d750b05c))
* **YouTube Music:** Add `Open Spotify links` patch (#5669) ([69414d0b0](https://github.com/0xAnasEzz/morphe-patches/commit/69414d0b0))
* **YouTube Music - Third-party lyrics:** Stylish share cards, fullscreen covers, and word highlight modes (#5451) ([dd06ee537](https://github.com/0xAnasEzz/morphe-patches/commit/dd06ee537))
* **YouTube - Hide layout components:** "Disable collapsing of replies" also stops shortening a reply when tapped ([33ce8335a](https://github.com/0xAnasEzz/morphe-patches/commit/33ce8335a))
* **YouTube - Hide video action buttons:** Add "Hide disabled Comments button" setting ([e3b46e4b5](https://github.com/0xAnasEzz/morphe-patches/commit/e3b46e4b5))
* **YouTube - Hide layout components:** Add "Disable collapsing of replies" setting for the comments ([e9c682a10](https://github.com/0xAnasEzz/morphe-patches/commit/e9c682a10))
* **YouTube - Playlist improvements:** Add "Restore old playlist button" setting ([8d6fe9630](https://github.com/0xAnasEzz/morphe-patches/commit/8d6fe9630))
* **YouTube - Disable auto feed refresh:** Add "Disable Home button feed refresh" setting ([805c4706f](https://github.com/0xAnasEzz/morphe-patches/commit/805c4706f))
* **YouTube Music - Crossfade:** Add "Fade on pause and resume" and "Crossfade on seek" settings (#5672) ([bd83b1ad9](https://github.com/0xAnasEzz/morphe-patches/commit/bd83b1ad9))
* **Reddit:** Add `Custom Feeds sidebar row` patch (#5674) ([9eefb2871](https://github.com/0xAnasEzz/morphe-patches/commit/9eefb2871))
* **Reddit - Hide navigation buttons:** Add shortcut buttons and a navigation bar button limit (#5665) ([d16f5db62](https://github.com/0xAnasEzz/morphe-patches/commit/d16f5db62))
* **YouTube - Hide layout components:** Add "Hide Shop button" setting for live chat (#5668) ([640ae7608](https://github.com/0xAnasEzz/morphe-patches/commit/640ae7608))
* **Reddit - Settings:** Regroup settings into pages named after the part of the app they change (#5632) ([08f556b56](https://github.com/0xAnasEzz/morphe-patches/commit/08f556b56))
* **YouTube - Hide Shorts components:** Add "Hide live streams" and "Hide posts" settings (#5652) ([3e9dc1f64](https://github.com/0xAnasEzz/morphe-patches/commit/3e9dc1f64))
* **YouTube Music:** Add `Discord Rich Presence` patch (#5609) ([c92502bf8](https://github.com/0xAnasEzz/morphe-patches/commit/c92502bf8))
* **YouTube:** Add `Enable scrolling in incognito` patch (#5645) ([b5b140bf7](https://github.com/0xAnasEzz/morphe-patches/commit/b5b140bf7))
* **YouTube - SponsorBlock:** Add "Show SponsorBlock chapters" setting (#5572) ([1baef0037](https://github.com/0xAnasEzz/morphe-patches/commit/1baef0037))
* **Reddit - Theme:** Add accent color and secondary background options (#5627) ([13f2a0151](https://github.com/0xAnasEzz/morphe-patches/commit/13f2a0151))
* **Reddit - Download location:** Add {postid} token to download file name pattern (#5631) ([8f332be1f](https://github.com/0xAnasEzz/morphe-patches/commit/8f332be1f))
* **Reddit - Theme:** Color the Reddit logo and older screens with Material You (#5616) ([b0fe5f8b4](https://github.com/0xAnasEzz/morphe-patches/commit/b0fe5f8b4))
* **Reddit:** Add `Content-type filter` patch (#5615) ([905ec07e5](https://github.com/0xAnasEzz/morphe-patches/commit/905ec07e5))
* **Reddit:** Add "Skip mature post dialog" patch (#5614) ([4780374f9](https://github.com/0xAnasEzz/morphe-patches/commit/4780374f9))
* **Reddit - Customize navigation bar:** Add Search tab, Glass tabs and top tabs size settings (#5610) ([6e552afc9](https://github.com/0xAnasEzz/morphe-patches/commit/6e552afc9))
* **Reddit:** Add `Finer text size` patch (#5605) ([535bb9d58](https://github.com/0xAnasEzz/morphe-patches/commit/535bb9d58))
* **Reddit - Customize navigation bar:** Add option to show the selected button's label beside its icon (#5602) ([fcdd25586](https://github.com/0xAnasEzz/morphe-patches/commit/fcdd25586))

### 🐛 Bug Fixes

* **Reddit - Settings in sidebar:** Open the settings after a link was opened in the app (#5714) ([f4c6ed431](https://github.com/0xAnasEzz/morphe-patches/commit/f4c6ed431))
* **YouTube - Advanced quality menu:** Automatically close the previous panel after opening advanced quality menu and fixed its stock header ([88f4f8093](https://github.com/0xAnasEzz/morphe-patches/commit/88f4f8093))
* **YouTube - Feed card layout:** "Classic" shows the action buttons of the cards while the classic template is not cached, such as after the app data is cleared ([973b17d59](https://github.com/0xAnasEzz/morphe-patches/commit/973b17d59))
* **YouTube - Hide layout components:** "Hide community posts" does not hide the shelf of the latest posts of a channel in the search results ([e93b49511](https://github.com/0xAnasEzz/morphe-patches/commit/e93b49511))
* **YouTube - Advanced quality menu:** Open advanced quality menu throught proto instead with performOnClick ([a287c9e78](https://github.com/0xAnasEzz/morphe-patches/commit/a287c9e78))
* **YouTube - Ask flyout menu:** Summary is blank, such as when Ask is not available in the country of the account ([50c3b3702](https://github.com/0xAnasEzz/morphe-patches/commit/50c3b3702))
* **YouTube - Feed card layout:** "Classic" does not show the watch progress bar on the thumbnails of the cards that YouTube sends ([749612ad6](https://github.com/0xAnasEzz/morphe-patches/commit/749612ad6))
* **YouTube - Keyword content filter:** Replies of a comment that is hidden by a keyword, and the button that shows them, are not hidden ([d1aaf00bf](https://github.com/0xAnasEzz/morphe-patches/commit/d1aaf00bf))
* **YouTube - Miniplayer:** "Continue watching on startup" does not restore the native queue if the app was swiped away while it keeps running ([33a452f09](https://github.com/0xAnasEzz/morphe-patches/commit/33a452f09))
* **YouTube - Copy text:** "Copy video title" does not copy the titles of the Shorts player ([793464053](https://github.com/0xAnasEzz/morphe-patches/commit/793464053))
* **YouTube - Advanced quality menu:** Quality menu of Shorts does not open, or is the menu of another player, such as when a Short is opened before the app ([63ff3accd](https://github.com/0xAnasEzz/morphe-patches/commit/63ff3accd))
* **YouTube - Feed card layout:** Comment button of the converted cards shows the comments of the first opened video for every other video, such as in the search results ([2c6939526](https://github.com/0xAnasEzz/morphe-patches/commit/2c6939526))
* **YouTube Music - Discord Rich Presence:** Keep the Discord status when logged in ([c54576a84](https://github.com/0xAnasEzz/morphe-patches/commit/c54576a84))
* **YouTube - Feed card layout:** Comments panel of the converted cards, such as in the search results, opens later than the comments panel of the cards that YouTube sends ([8479a682c](https://github.com/0xAnasEzz/morphe-patches/commit/8479a682c))
* **YouTube - Hide layout components:** "Hide video labels" does not hide the labels of the cards of a newer A/B test, whose theme is before their icon ([003c6b9eb](https://github.com/0xAnasEzz/morphe-patches/commit/003c6b9eb))
* **YouTube:** Patches do not find the elements of a newer A/B test, whose template names end with ".e" instead of ".eml", such as the feed cards, the shelves and the titles ([2f4640a66](https://github.com/0xAnasEzz/morphe-patches/commit/2f4640a66))
* **YouTube - Shorts action buttons:** Buttons jump around and do not match the action buttons (#5666) ([be6b72f51](https://github.com/0xAnasEzz/morphe-patches/commit/be6b72f51))
* **YouTube Music - Discord Rich Presence:** Log in with Discord OAuth instead of the account token (#5671) ([315b69d1b](https://github.com/0xAnasEzz/morphe-patches/commit/315b69d1b))
* **YouTube - Spoof video streams:** Videos cannot be played after scrolling many Shorts in incognito mode ([624a81704](https://github.com/0xAnasEzz/morphe-patches/commit/624a81704))
* **YouTube - Spoof video streams:** Streams cannot be fetched in incognito mode (#5644) ([4c2f8ceb5](https://github.com/0xAnasEzz/morphe-patches/commit/4c2f8ceb5))
* **YouTube - Feed view count:** View count is not shown on the newer feed cards, the videos of playlists and the watch history (#5626) ([9ca440594](https://github.com/0xAnasEzz/morphe-patches/commit/9ca440594))
* **YouTube - Download post images:** Download button is missing on posts of the feed and of the community of a channel (#5617) ([1b86e3adf](https://github.com/0xAnasEzz/morphe-patches/commit/1b86e3adf))
* **YouTube:** Onscreen keyboard covers the text field of the Ask panel ([dc367306f](https://github.com/0xAnasEzz/morphe-patches/commit/dc367306f))
* **YouTube - Theme:** Home feed shows the gray page background sent by the server instead of the theme color on 21.44+ ([d6b976928](https://github.com/0xAnasEzz/morphe-patches/commit/d6b976928))
* **YouTube - Hide layout components:** "Hide video labels" does not hide the labels of Shorts ([c66778638](https://github.com/0xAnasEzz/morphe-patches/commit/c66778638))
* **YouTube - Theme:** Status bar icons of the Shorts player do not follow the color of the bar, such as black icons on the black bar with the opaque navigation bar style or the app default dark color ([56cef1d42](https://github.com/0xAnasEzz/morphe-patches/commit/56cef1d42))
* **Reddit - Customize post layout:** Hide view count does not hide the view count in profile Posts and Comments tabs (#5604) ([c0bc87be9](https://github.com/0xAnasEzz/morphe-patches/commit/c0bc87be9))

## [2.5.0-dev.7.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.7.fork.1) (2026-11-30)

### ✨ New Features

* **YouTube Music - Enable audio/video switch:** Improve audio/video switching (#5606) ([41355a789](https://github.com/0xAnasEzz/morphe-patches/commit/41355a789))
* **Reddit - Settings:** Highlight new settings and add "Mark all settings as seen" setting ([37b130e46](https://github.com/0xAnasEzz/morphe-patches/commit/37b130e46))
* **YouTube Music - Third-party lyrics:** Add live lyrics strip below track title, fix word-sync clock jumps, and normalize mora-split romaji (#5527) ([a8ab3cb19](https://github.com/0xAnasEzz/morphe-patches/commit/a8ab3cb19))
* **Reddit - High-contrast navigation buttons:** Also apply to the top tabs (#5599) ([6e5baef24](https://github.com/0xAnasEzz/morphe-patches/commit/6e5baef24))
* **Reddit - Sanitize sharing links:** Add share link domain option (#5598) ([95efb26b1](https://github.com/0xAnasEzz/morphe-patches/commit/95efb26b1))
* **Reddit - Customize navigation bar:** Add option to show only the selected button's label (#5597) ([5911bacce](https://github.com/0xAnasEzz/morphe-patches/commit/5911bacce))
* **Reddit:** Add `Default video quality` patch (#5590) ([074cabbf1](https://github.com/0xAnasEzz/morphe-patches/commit/074cabbf1))
* **YouTube - Hide Shorts components:** Add "Disable horizontal swiping" setting (#5588) ([1d033ea41](https://github.com/0xAnasEzz/morphe-patches/commit/1d033ea41))
* **Reddit - Hide navigation buttons:** Add navigation bar editor (#5584) ([841bd93f5](https://github.com/0xAnasEzz/morphe-patches/commit/841bd93f5))
* **Reddit:** Add `Theme` patch (#5578) ([d4d1a6d86](https://github.com/0xAnasEzz/morphe-patches/commit/d4d1a6d86))

### 🐛 Bug Fixes

* **YouTube - AI channel filter:** "Report AI channel" cannot find the channel of any video (#5612) ([cd67e8f0e](https://github.com/0xAnasEzz/morphe-patches/commit/cd67e8f0e))
* **Reddit - Hide navigation buttons:** App crashes on startup with 2026.40.0 and lower ([89535bae7](https://github.com/0xAnasEzz/morphe-patches/commit/89535bae7))
* **YouTube - Hide layout components:** "Hide floating microphone button" does not work with some server experiments ([63d7e8fed](https://github.com/0xAnasEzz/morphe-patches/commit/63d7e8fed))
* **YouTube Music - Crossfade:** Do not show an error toast when a track plays without ExoPlayer (#5595) ([ce94cf775](https://github.com/0xAnasEzz/morphe-patches/commit/ce94cf775))
* **YouTube - Ambient mode:** Enhanced Ambient mode shows a black comment box with a black theme color after another panel was opened ([f1487375d](https://github.com/0xAnasEzz/morphe-patches/commit/f1487375d))

## [2.5.0-dev.5.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.5.fork.2) (2026-11-30)

### ✨ New Features

* **Reddit - Customize navigation bar:** Rename and regroup the navigation bar settings (#5585) ([e8a7c7d22](https://github.com/0xAnasEzz/morphe-patches/commit/e8a7c7d22))
* **Reddit:** Add `Repost button downloads` patch (#5582) ([95380fbbe](https://github.com/0xAnasEzz/morphe-patches/commit/95380fbbe))
* **Reddit:** Add `Double-tap to upvote` patch (#5570) ([779fe2d7b](https://github.com/0xAnasEzz/morphe-patches/commit/779fe2d7b))

### 🐛 Bug Fixes

* **YouTube - Seekbar:** Smooth seekbar moves in steps after a seek ([a36214f0e](https://github.com/0xAnasEzz/morphe-patches/commit/a36214f0e))
* **YouTube:** Crashes on older Android versions when adding a video to the queue or using the web sign in ([082a74709](https://github.com/0xAnasEzz/morphe-patches/commit/082a74709))
* **YouTube - Litho filter:** Crash after rotating the device when filtered related videos are removed in landscape ([3c47a9186](https://github.com/0xAnasEzz/morphe-patches/commit/3c47a9186))
* **YouTube - Force original audio:** 60 fps videos drop most frames at playback speeds above 1x ([354fc225b](https://github.com/0xAnasEzz/morphe-patches/commit/354fc225b))

## [2.5.0-dev.5.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.5.fork.1) (2026-11-29)

### ✨ New Features

* **Reddit:** Add `Comment emoji reply` patch (#5575) ([e5e2e99c9](https://github.com/0xAnasEzz/morphe-patches/commit/e5e2e99c9))
* **Reddit - Glass navigation bar:** Add presets (#5574) ([3b3fc648e](https://github.com/0xAnasEzz/morphe-patches/commit/3b3fc648e))
* **Reddit:** Add `Hide suspension banner` patch (#5577) ([2fe84697a](https://github.com/0xAnasEzz/morphe-patches/commit/2fe84697a))
* **Reddit:** Add `Disable trackers` patch (#5576) ([f67e55071](https://github.com/0xAnasEzz/morphe-patches/commit/f67e55071))
* **Reddit - Full-screen reply:** Add a button to quote the comment you're replying to (#5568) ([451c691c7](https://github.com/0xAnasEzz/morphe-patches/commit/451c691c7))
* **YouTube - Ghost mode:** Ask how to open video links from other apps (#5545) ([59a70d240](https://github.com/0xAnasEzz/morphe-patches/commit/59a70d240))
* **YouTube:** Add `Shorts action buttons` patch (#5546) ([25f9546b5](https://github.com/0xAnasEzz/morphe-patches/commit/25f9546b5))
* **YouTube - SponsorBlock:** Show existing vote count in voting dialog (#5566) ([b9d57b406](https://github.com/0xAnasEzz/morphe-patches/commit/b9d57b406))
* **YouTube - Ghost mode:** Don't save searches to the search history while Ghost mode is on (#5553) ([fb1f89614](https://github.com/0xAnasEzz/morphe-patches/commit/fb1f89614))

### 🐛 Bug Fixes

* **YouTube Music - Miniplayer previous and next buttons:** Do not skip tracks in other music apps ([4a8395b56](https://github.com/0xAnasEzz/morphe-patches/commit/4a8395b56))
* **Reddit - Glass navigation bar:** Selected pill sits low and the touch ripple spills out of the glass (#5567) ([e27b6df3b](https://github.com/0xAnasEzz/morphe-patches/commit/e27b6df3b))
* **YouTube - Ghost mode:** Save button opens the account switcher instead of saving the video ([37fc7dbb0](https://github.com/0xAnasEzz/morphe-patches/commit/37fc7dbb0))
* **YouTube - Series tracking:** App crashes on playback when the media session hooks run after Restore original titles ([009955794](https://github.com/0xAnasEzz/morphe-patches/commit/009955794))
* **YouTube / YouTube Music - Force original audio:** Video quality can be limited to 480p after returning from the background ([b55f1385d](https://github.com/0xAnasEzz/morphe-patches/commit/b55f1385d))
* **YouTube - Seekbar:** Improve the smooth seekbar code ([2b2705641](https://github.com/0xAnasEzz/morphe-patches/commit/2b2705641))
* **YouTube - Ghost mode:** Toolbar button moves away on the You tab and does not come back after search results (#5554) ([11edf03e9](https://github.com/0xAnasEzz/morphe-patches/commit/11edf03e9))
* **YouTube - Ghost mode:** Hide "Play in Ghost mode" from the video player menu (#5552) ([c6702772f](https://github.com/0xAnasEzz/morphe-patches/commit/c6702772f))
* **Reddit - Hide media viewer components:** Restore status bar toggling on HyperOS (#5548) ([d57d6a56a](https://github.com/0xAnasEzz/morphe-patches/commit/d57d6a56a))
* **YouTube - Theme:** Generalize the removal of the fade at the end of the collapsed description by hiding its element instead of matching its gradient colors ([7b40b999b](https://github.com/0xAnasEzz/morphe-patches/commit/7b40b999b))

## [2.5.0-dev.4.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.4.fork.1) (2026-11-29)

### ✨ New Features

* **YouTube:** Add `Casting` patch (#5484) ([496c250af](https://github.com/0xAnasEzz/morphe-patches/commit/496c250af))
* **Reddit:** Add `Immersive mode` patch (#5516) ([ff3a3ab32](https://github.com/0xAnasEzz/morphe-patches/commit/ff3a3ab32))

### 🐛 Bug Fixes

* **YouTube Music - Third-party lyrics:** Do not detect sections with AI while showing sections is off (#5509) ([e6bbe93a5](https://github.com/0xAnasEzz/morphe-patches/commit/e6bbe93a5))
* **YouTube Music - Third-party lyrics:** Do not show a translation error for lyrics already in the requested language (#5508) ([f4ca2a74b](https://github.com/0xAnasEzz/morphe-patches/commit/f4ca2a74b))
* **YouTube Music - Downloads:** Sync download status and fix a crash (#5453) ([3c937e0cb](https://github.com/0xAnasEzz/morphe-patches/commit/3c937e0cb))

## [2.5.0-dev.3.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.3.fork.3) (2026-11-29)

### 🐛 Bug Fixes

* **Theme:** App crashes on launch with a light theme color set while patching and the dark theme color left to the app ([3fa40ab86](https://github.com/0xAnasEzz/morphe-patches/commit/3fa40ab86))
* **YouTube - Feed card layout:** Rounded corners of the cards show a light arc, such as with the avatar glow, as they clip each drawing of the card on its own ([4ffedf2f5](https://github.com/0xAnasEzz/morphe-patches/commit/4ffedf2f5))
* **YouTube - Comment search:** Scrolling the found comments stutters whenever a page of comments loads, as its hidden comments are laid out before they are hidden ([c86dd1b69](https://github.com/0xAnasEzz/morphe-patches/commit/c86dd1b69))
* **YouTube - Comment search:** Scrolling the found comments lags, as each hidden comment stays in the list as an empty item ([e8acaf71c](https://github.com/0xAnasEzz/morphe-patches/commit/e8acaf71c))

## [2.5.0-dev.3.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.3.fork.2) (2026-11-28)

### ✨ New Features

* **YouTube - Seekbar:** Add "Enable smooth seekbar" setting (#5532) ([b772935cc](https://github.com/0xAnasEzz/morphe-patches/commit/b772935cc))

### 🐛 Bug Fixes

* **YouTube - Hide layout components:** "Hide video labels" does not hide the labels of the videos on 20.26, such as "Auto-dubbed" ([13e64613f](https://github.com/0xAnasEzz/morphe-patches/commit/13e64613f))
* **YouTube:** "Replay slower" swipe gesture interferes with precise seeking (#5492) ([65b4dcf32](https://github.com/0xAnasEzz/morphe-patches/commit/65b4dcf32))
* **Spoof video streams:** Settings screen stays in memory after it is closed (#5518) ([5e2170396](https://github.com/0xAnasEzz/morphe-patches/commit/5e2170396))

## [2.5.0-dev.3.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.3.fork.1) (2026-11-28)

### ✨ New Features

* **YouTube - Miniplayer:** Add "Continue watching on startup" setting (#5436) ([28c833deb](https://github.com/0xAnasEzz/morphe-patches/commit/28c833deb))
* **YouTube:** Add `Open shared links` patch (#5482) ([aee997385](https://github.com/0xAnasEzz/morphe-patches/commit/aee997385))
* **YouTube:** Add `Restore old Cast behavior` patch (#5441) ([cb4edf2f9](https://github.com/0xAnasEzz/morphe-patches/commit/cb4edf2f9))

### 🐛 Bug Fixes

* **YouTube - Restore old Cast behavior:** Minimize the player when swiped down while casting (#5510) ([2fe8d244e](https://github.com/0xAnasEzz/morphe-patches/commit/2fe8d244e))
* **YouTube - Ambient mode:** Enhanced Ambient mode shows no light around the player with a theme color (#5496) ([f2c047ef7](https://github.com/0xAnasEzz/morphe-patches/commit/f2c047ef7))

## [2.5.0-dev.2.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.2.fork.2) (2026-11-28)

### ✨ New Features

* **YouTube - Video delay:** Support negative video delay (#5475) ([b17c1cdb4](https://github.com/0xAnasEzz/morphe-patches/commit/b17c1cdb4))
* **YouTube - Download post images:** Download images in the quality they were uploaded in ([f481b3e9b](https://github.com/0xAnasEzz/morphe-patches/commit/f481b3e9b))
* **Reddit:** Add `High-contrast navigation buttons` patch (#5460) ([fd975d475](https://github.com/0xAnasEzz/morphe-patches/commit/fd975d475))
* **Reddit:** Add `Create button in communities` patch (#5457) ([5bc3e6601](https://github.com/0xAnasEzz/morphe-patches/commit/5bc3e6601))

### 🐛 Bug Fixes

* **YouTube - Feed card layout:** "Default" gives the cards of the server the style of the converted cards, without their rounded bottom corners, instead of only removing the blurred avatar background ([2048bd754](https://github.com/0xAnasEzz/morphe-patches/commit/2048bd754))
* **YouTube / YouTube Music - Glass menus:** Rows of choice dialogs that are narrower than half of the dialog keep an opaque background, such as "Double-tap to seek" ([70976c9f6](https://github.com/0xAnasEzz/morphe-patches/commit/70976c9f6))
* **YouTube - Restore old video action bar:** "Classic Two-Rows" still shows one row on 20.26 while the template cache has never had the channel bar ([50519a9fe](https://github.com/0xAnasEzz/morphe-patches/commit/50519a9fe))
* **YouTube - Theme:** The status bar and the navigation bar of the Shorts player stay black or light instead of the dark theme color, such as with the glass navigation bar ([49ee46c05](https://github.com/0xAnasEzz/morphe-patches/commit/49ee46c05))
* **YouTube - Theme:** The ambient mode light below the player ends at a hard black edge with a dark theme color on 21.47 ([c5a3fac62](https://github.com/0xAnasEzz/morphe-patches/commit/c5a3fac62))
* **YouTube - Feed card layout:** Give every card the style of the converted cards, so the cards show no light arcs, and add the card layouts with the avatar glow ([51d3bddc2](https://github.com/0xAnasEzz/morphe-patches/commit/51d3bddc2))
* **YouTube - Theme:** Fade at the end of the collapsed description uses the theme background color instead of being removed ([2c31fe4c8](https://github.com/0xAnasEzz/morphe-patches/commit/2c31fe4c8))
* **YouTube Music - Third-party lyrics:** Prevent lyrics panel from scrolling past the footer (#5476) ([c3d3fd72c](https://github.com/0xAnasEzz/morphe-patches/commit/c3d3fd72c))
* **Reddit - Glass navigation bar:** Keep the selected pill and buttons centred in the glass at any height (#5461) ([9a5b7aa21](https://github.com/0xAnasEzz/morphe-patches/commit/9a5b7aa21))
* **Reddit - Glass navigation bar:** Gap between the top bar buttons and the tab capsule (#5459) ([0b6f5f4c2](https://github.com/0xAnasEzz/morphe-patches/commit/0b6f5f4c2))
* **YouTube Music - Downloads:** Downloaded songs show as videos with a black player background ([59b868887](https://github.com/0xAnasEzz/morphe-patches/commit/59b868887))

## [2.5.0-dev.2.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.5.0-dev.2.fork.1) (2026-11-27)

### ✨ New Features

* **YouTube - Custom branding:** 🍴 Add 'Music dark' app icon ([84fb88ec7](https://github.com/0xAnasEzz/morphe-patches/commit/84fb88ec7))
* **YouTube - Custom branding:** 🍴 Add 'Play dark' app icon ([64fbad541](https://github.com/0xAnasEzz/morphe-patches/commit/64fbad541))
* **YouTube - Hide layout components:** Add "Hide 'Privacy Policy' 'Terms of Service' footer" setting ([d0fc54d45](https://github.com/0xAnasEzz/morphe-patches/commit/d0fc54d45))
* **YouTube - Custom branding:** Add the launcher icons of YouTube 21.47 ([3bcdb5338](https://github.com/0xAnasEzz/morphe-patches/commit/3bcdb5338))
* **YouTube - Shorts autoplay:** Add Autoplay toggle to the Shorts player menu (#5448) ([2bce34cbd](https://github.com/0xAnasEzz/morphe-patches/commit/2bce34cbd))
* **Reddit - Glass navigation bar:** Frosted glass for the top bar buttons and tabs (#5433) ([79bd6b9de](https://github.com/0xAnasEzz/morphe-patches/commit/79bd6b9de))
* **Reddit - Settings:** Show only sub-pages on the root settings page (#5427) ([cafc21bf4](https://github.com/0xAnasEzz/morphe-patches/commit/cafc21bf4))
* **Reddit - Glass navigation bar:** Top bar with tabs is see-through once the feed scrolls (#5429) ([2859f757b](https://github.com/0xAnasEzz/morphe-patches/commit/2859f757b))

### 🐛 Bug Fixes

* **YouTube - Playback speed:** App crashes when tapping the playback speed overlay button with the old speed menu ([3387325cb](https://github.com/0xAnasEzz/morphe-patches/commit/3387325cb))
* **YouTube - Feed card layout:** Remove the blurred avatar background at the bottom of the cards, which shows light arcs at its corners, and the tinted background of the converted cards ([aa6b6cbd1](https://github.com/0xAnasEzz/morphe-patches/commit/aa6b6cbd1))
* **Custom branding:** Show icon gradients on the HyperOS 4 launcher ([ba41adab4](https://github.com/0xAnasEzz/morphe-patches/commit/ba41adab4))
* **YouTube - Snackbar:** The text of a custom snackbar stays dark when it is not colored when created, such as "Comment added" in Shorts on 21.47 ([420a3355a](https://github.com/0xAnasEzz/morphe-patches/commit/420a3355a))
* **YouTube - Open post images in fullscreen:** Fix crash when a feed has a post with images ([9c098c17e](https://github.com/0xAnasEzz/morphe-patches/commit/9c098c17e))
* **Reddit - Glass navigation bar:** Search button is no longer drawn over bottom sheets (#5428) ([5ccb244e0](https://github.com/0xAnasEzz/morphe-patches/commit/5ccb244e0))

## [2.4.0-fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-fork.3) (2026-11-27)

### ✨ New Features

* **Reddit - Settings:** Split Layout into sub-pages (#5416) ([eb48b027d](https://github.com/0xAnasEzz/morphe-patches/commit/eb48b027d))

### 🐛 Bug Fixes

* **YouTube - Theme:** The fade at the end of the collapsed description shows as a dark band with a custom theme color ([60bef1ad5](https://github.com/0xAnasEzz/morphe-patches/commit/60bef1ad5))
* **YouTube - Feed card layout:** "Default" adds the spacing and the rounded corners of the cards to the cards of a newer A/B test, instead of showing them as YouTube sends them ([57ab1de40](https://github.com/0xAnasEzz/morphe-patches/commit/57ab1de40))
* **YouTube / YouTube Music - Glass menus:** Bottom sheets are not drawn as glass and a "R.id.design_bottom_sheet is null" toast shows when the patch class loads before the app context is set ([fb347595c](https://github.com/0xAnasEzz/morphe-patches/commit/fb347595c))

## [2.4.0-fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-fork.2) (2026-11-27)

### ✨ New Features

* **YouTube - Hide status bar:** Add tabletop-only mode for foldable phones (#5379) ([778532562](https://github.com/0xAnasEzz/morphe-patches/commit/778532562))
* **Reddit - Glass navigation bar:** Add "Tabs in top bar" setting with tab pills (#5411) ([f379c0edc](https://github.com/0xAnasEzz/morphe-patches/commit/f379c0edc))
* **Reddit - Settings:** Add search to the Morphe settings (#5407) ([7b804f7b6](https://github.com/0xAnasEzz/morphe-patches/commit/7b804f7b6))
* **YouTube - Return YouTube Dislike:** Show dislikes in the 'Video details' section of the description (#5404) ([20acb1bb4](https://github.com/0xAnasEzz/morphe-patches/commit/20acb1bb4))
* **YouTube - Hide layout components:** Add "Hide auto-generated chapters" setting (#5400) ([2c91f3bad](https://github.com/0xAnasEzz/morphe-patches/commit/2c91f3bad))
* **YouTube - Captions:** Add "Default" option to "Auto captions visibility" ([05e15e123](https://github.com/0xAnasEzz/morphe-patches/commit/05e15e123))

### 🐛 Bug Fixes

* **YouTube - Restore old video action bar:** "Classic Two-Rows" shows one row after the app starts without the channel bar in its template cache, such as on 20.26 ([2f9750042](https://github.com/0xAnasEzz/morphe-patches/commit/2f9750042))
* **YouTube - Theme:** The header of the Shorts shelf in the home feed keeps a gray background when the feed has no cards ([c69e95b9e](https://github.com/0xAnasEzz/morphe-patches/commit/c69e95b9e))
* **YouTube - Theme:** The watch page is black instead of the dark theme color on 21.47 ([e14a2ab87](https://github.com/0xAnasEzz/morphe-patches/commit/e14a2ab87))
* **YouTube - Glass menus:** A dark panel stays inside the glass of menus shown over a video, such as the dropdown of the Shorts header ([290360620](https://github.com/0xAnasEzz/morphe-patches/commit/290360620))
* **YouTube - Snackbar:** The text of a custom snackbar stays dark when the message has no color of its own, such as "Comment added" in Shorts ([d889f1491](https://github.com/0xAnasEzz/morphe-patches/commit/d889f1491))
* **YouTube - Comment search:** Parts of the shown comments are hidden while searching, such as the like count ([b38a3e233](https://github.com/0xAnasEzz/morphe-patches/commit/b38a3e233))
* **YouTube - Hide Shorts components:** The header of a shelf with only Shorts stays in the modern home feed layout, such as "Breaking news" ([33fb24c41](https://github.com/0xAnasEzz/morphe-patches/commit/33fb24c41))
* **YouTube Music - Sonos Cast:** Stop linking the phone volume to the speaker (#5403) ([c68a7cd31](https://github.com/0xAnasEzz/morphe-patches/commit/c68a7cd31))
* **YouTube Music - Third-party lyrics:** Show why the AI connection test failed and use the latest Gemini model (#5394) ([f727b66ff](https://github.com/0xAnasEzz/morphe-patches/commit/f727b66ff))
* **YouTube - Open post images in fullscreen:** Images of posts open the posts feed in the feed cards (#5384) ([6fa7b4385](https://github.com/0xAnasEzz/morphe-patches/commit/6fa7b4385))

## [2.4.0-fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-fork.1) (2026-11-26)

### ✨ New Features

* **Reddit - AutoModerator comments:** Also hide bot and pinned moderator comments (#5364) ([b03d4cf04](https://github.com/0xAnasEzz/morphe-patches/commit/b03d4cf04))
* **Reddit - Glass navigation bar:** Add "Glass strength" setting (#5363) ([3bf57bf4c](https://github.com/0xAnasEzz/morphe-patches/commit/3bf57bf4c))
* **Reddit - Glass navigation bar:** Add "Search button" setting (#5360) ([17fe42310](https://github.com/0xAnasEzz/morphe-patches/commit/17fe42310))
* **Spoof video streams:** Update yt-dlp-ejs (#5369) ([6e1b8d475](https://github.com/0xAnasEzz/morphe-patches/commit/6e1b8d475))
* **YouTube - Hide ads:** Hide YouTube Premium exclusive videos ([50e48c9ab](https://github.com/0xAnasEzz/morphe-patches/commit/50e48c9ab))

### 🐛 Bug Fixes

* **YouTube - Voice over translation:** Show a message when the video has no captions ([a34a3409e](https://github.com/0xAnasEzz/morphe-patches/commit/a34a3409e))
* **YouTube - SponsorBlock:** New segment is marked at the first frame such as at 00:00.040, instead of the start of the video after a seek to the start, such as with the rewind button (#5355) ([bdb64f945](https://github.com/0xAnasEzz/morphe-patches/commit/bdb64f945))
* **YouTube - Comment search:** Scrolling the comments lags while searching (#5356) ([97a45eb82](https://github.com/0xAnasEzz/morphe-patches/commit/97a45eb82))
* **Reddit - Show flairs in home feed:** Flairs are shown twice for classic text posts in subreddit feeds ([92d8f9e06](https://github.com/0xAnasEzz/morphe-patches/commit/92d8f9e06))
* **YouTube Music - Third-party lyrics:** Stop AI connection test from failing with a valid key ([743bed7ee](https://github.com/0xAnasEzz/morphe-patches/commit/743bed7ee))
* **YouTube - Feed card layout:** "Default" removes the spacing between the videos of the lists without the cards of a newer A/B test, such as the Subscriptions feed (#5353) ([abe377f45](https://github.com/0xAnasEzz/morphe-patches/commit/abe377f45))
* **YouTube Music - Android Auto:** Home loads with missing sections or wrong layout (#5325) ([f834703c0](https://github.com/0xAnasEzz/morphe-patches/commit/f834703c0))
* **YouTube Music - Downloads:** Fix seeking and duration of downloaded songs (#5352) ([c7c81b899](https://github.com/0xAnasEzz/morphe-patches/commit/c7c81b899))
* **YouTube - Keyword content filter:** Check the channel when filtering “Latest from” Shorts in search (#5248) ([59bdab655](https://github.com/0xAnasEzz/morphe-patches/commit/59bdab655))
* **YouTube - Return YouTube Username:** Handles are not replaced in the feed cards ([e5c256863](https://github.com/0xAnasEzz/morphe-patches/commit/e5c256863))
* **YouTube - Hide layout components:** "Hide 'Members only' chip" leaves an empty space in the channel filter bar and does not select the 'Public' chip ([63578d123](https://github.com/0xAnasEzz/morphe-patches/commit/63578d123))

### 🚀 Updated App Support

* **Reddit:** Add experimental support for `2026.48.0` (#5358) ([d0b92b1c9](https://github.com/0xAnasEzz/morphe-patches/commit/d0b92b1c9))

## [2.4.0-dev.14.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.14.fork.2) (2026-11-26)

### 🐛 Bug Fixes

* **YouTube - Spoof video streams:** Truncated base64 response and reset warm-up page address ([db5649bec](https://github.com/0xAnasEzz/morphe-patches/commit/db5649bec))

## [2.4.0-dev.14.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.14.fork.1) (2026-11-25)

### ✨ New Features

* **Reddit - Glass navigation bar:** Add "Bar position" and "Show labels" settings (#5339) ([aa46fca7a](https://github.com/0xAnasEzz/morphe-patches/commit/aa46fca7a))
* **Reddit:** Add `Settings in sidebar` patch (#5334) ([ff1b9d9cd](https://github.com/0xAnasEzz/morphe-patches/commit/ff1b9d9cd))
* **YouTube - Navigation bar:** Support "Account switcher shortcut" on versions before 21.30 ([0d3e6d650](https://github.com/0xAnasEzz/morphe-patches/commit/0d3e6d650))
* **YouTube - Hide status bar:** Add "Keep player below display cutout" (#5328) ([eb4cafcba](https://github.com/0xAnasEzz/morphe-patches/commit/eb4cafcba))
* **YouTube - Fullscreen video scale:** Add "Fullscreen video alignment" setting (#5307) ([4873b5a2c](https://github.com/0xAnasEzz/morphe-patches/commit/4873b5a2c))

### 🐛 Bug Fixes

* **YouTube - Glass menus:** Menus shown as a dropdown, such as the dropdown of the Shorts header, are not drawn as glass ([d8fe33490](https://github.com/0xAnasEzz/morphe-patches/commit/d8fe33490))
* **YouTube - Navigation bar:** Subscriptions button is missing when YouTube moves it to a tab of Home and sends the navigation buttons without labels (#5346) ([e3c8b4c7a](https://github.com/0xAnasEzz/morphe-patches/commit/e3c8b4c7a))
* **YouTube - Feed card layout:** Save button of the cards with action buttons is not filled for the videos saved before the app is opened, and does not follow the Watch later button of the thumbnails (#5347) ([a76caaadc](https://github.com/0xAnasEzz/morphe-patches/commit/a76caaadc))
* **YouTube - Restore original titles:** Link cards of a description that is not translated, such as of a playlist, are replaced by the plain link (#5348) ([98aa63045](https://github.com/0xAnasEzz/morphe-patches/commit/98aa63045))
* **YouTube - Video quality:** Shorts play at a lower quality with the clients other than TV, Web and Mobile Web on devices whose video decoder lists a landscape size (#5349) ([09fae2248](https://github.com/0xAnasEzz/morphe-patches/commit/09fae2248))
* **YouTube - Hide layout components:** "Hide mix playlists" does not hide mixes of the new feed card layout, and "Hide video labels" hides "Members only" badges and no longer hides labels in search results ([369fde4fa](https://github.com/0xAnasEzz/morphe-patches/commit/369fde4fa))
* **YouTube - Hide layout components:** Change "Hide horizontal shelves" to default off ([3cabaa11c](https://github.com/0xAnasEzz/morphe-patches/commit/3cabaa11c))
* **YouTube Music - Downloads:** Download podcast fails (#5342) ([271fbe15b](https://github.com/0xAnasEzz/morphe-patches/commit/271fbe15b))
* **YouTube / YouTube Music - Glass menus:** Blur behind menus while the battery saver is on, glass from the first frame and on the "Please wait" dialog of downloads (#5324) ([e73d6d310](https://github.com/0xAnasEzz/morphe-patches/commit/e73d6d310))
* **YouTube:** App keeps using the CPU until it's closed, also in the background, when Litho layouts are calculated again in a loop (#5331) ([7b9d1018e](https://github.com/0xAnasEzz/morphe-patches/commit/7b9d1018e))
* **YouTube / YouTube Music - Video effects:** HDR videos are too dark when an effect is used, and effects do not apply to a video opened again with the effect off ([557cfb0b6](https://github.com/0xAnasEzz/morphe-patches/commit/557cfb0b6))

## [2.4.0-dev.12.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.12.fork.1) (2026-11-25)

### ✨ New Features

* **YouTube Music - Third-party lyrics:** Add fullscreen lyrics mode (#5076) ([8822fdf13](https://github.com/0xAnasEzz/morphe-patches/commit/8822fdf13))
* **Reddit:** Add `See-through status bar` patch (#5280) ([e09ea081d](https://github.com/0xAnasEzz/morphe-patches/commit/e09ea081d))
* **Reddit:** Add `Video playback speed` patch (#5308) ([df23e08e1](https://github.com/0xAnasEzz/morphe-patches/commit/df23e08e1))
* **Reddit:** Add `Hide community menu badge` patch (#5303) ([b637a41d7](https://github.com/0xAnasEzz/morphe-patches/commit/b637a41d7))
* **Reddit:** Add `Hide comment flairs and badges` patch (#5298) ([e8002283f](https://github.com/0xAnasEzz/morphe-patches/commit/e8002283f))
* **Reddit:** Add `Hide community highlights` patch (#5297) ([5719bd041](https://github.com/0xAnasEzz/morphe-patches/commit/5719bd041))
* **Reddit:** Add `Hide Answers preview` patch (#5296) ([e0b97a346](https://github.com/0xAnasEzz/morphe-patches/commit/e0b97a346))
* **Reddit:** Add `Disable post detail swipe` patch (#5295) ([70ea4acc2](https://github.com/0xAnasEzz/morphe-patches/commit/70ea4acc2))
* **Reddit - Customize post layout:** Add option to hide the view count (#5286) ([4ea330d8d](https://github.com/0xAnasEzz/morphe-patches/commit/4ea330d8d))
* **Reddit - Hide post buttons:** Add `Hide vote count` and `Hide Share count` options (#5285) ([44b6ba690](https://github.com/0xAnasEzz/morphe-patches/commit/44b6ba690))
* **Reddit - Home feed tabs:** Add `Disable home feed swipe` option (#5284) ([04deda5a8](https://github.com/0xAnasEzz/morphe-patches/commit/04deda5a8))
* **YouTube - Hide layout components:** Add `Duration filter` (#5277) ([e52445701](https://github.com/0xAnasEzz/morphe-patches/commit/e52445701))

### 🐛 Bug Fixes

* **Reddit - Show flairs in home feed:** Flairs are shown twice for classic posts in subreddit feeds (#5299) ([a32154dde](https://github.com/0xAnasEzz/morphe-patches/commit/a32154dde))
* **YouTube Music - Third-party lyrics:** Lyrics button is disabled for tracks without official lyrics (#5293) ([d13862182](https://github.com/0xAnasEzz/morphe-patches/commit/d13862182))
* **YouTube - Navigation bar:** Account switcher shortcut closes right away on `21.30` ([b99460790](https://github.com/0xAnasEzz/morphe-patches/commit/b99460790))
* **Reddit - Keep media viewer in subreddit:** Media viewer gets stuck on a loading screen when the subreddit has no more media (#5312) ([2439f9073](https://github.com/0xAnasEzz/morphe-patches/commit/2439f9073))
* **Reddit - Glass navigation bar:** Frosted glass blur slides with the bar when it hides (#5309) ([f4f56881f](https://github.com/0xAnasEzz/morphe-patches/commit/f4f56881f))
* **YouTube - Hide Shorts components:** Search results show empty cells after Shorts are opened from them, when Shorts are hidden in the home feed ([f18a2e3fa](https://github.com/0xAnasEzz/morphe-patches/commit/f18a2e3fa))
* **YouTube - Restore original titles:** Miniplayer title stays loading after a Short is opened while a video is in the miniplayer ([bec3acc8f](https://github.com/0xAnasEzz/morphe-patches/commit/bec3acc8f))
* **YouTube - Video quality:** Videos do not play with a default quality whose formats are all larger than the video decoder of the device supports, and the next Shorts use the qualities of the Short playing ([cd64c6fd8](https://github.com/0xAnasEzz/morphe-patches/commit/cd64c6fd8))

## [2.4.0-dev.11.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.11.fork.2) (2026-11-25)

### ✨ New Features

* **YouTube Music - Navigation bar:** Add "Hide Samples button" setting for the toolbar ([798292807](https://github.com/0xAnasEzz/morphe-patches/commit/798292807))
* **Reddit - Glass navigation bar:** Add Frosted glass style (#5282) ([fcd4fa5d3](https://github.com/0xAnasEzz/morphe-patches/commit/fcd4fa5d3))
* **YouTube - Change form factor:** Hide the navigation bar on a car display (#4933) ([bc14cd68d](https://github.com/0xAnasEzz/morphe-patches/commit/bc14cd68d))

### 🐛 Bug Fixes

* **YouTube - Video quality:** Shorts still do not play with the TV, Web and Mobile Web clients and a default quality, when the quality has no format of the codec playing or the Short does not fill the player ([65dbef68d](https://github.com/0xAnasEzz/morphe-patches/commit/65dbef68d))
* **YouTube:** Video description shows an older like and view count (#5301) ([a9f29f998](https://github.com/0xAnasEzz/morphe-patches/commit/a9f29f998))
* **YouTube - Spoof video streams:** Web and Mobile Web clients keep failing after a stream failed, until the network is turned off and on ([a42820724](https://github.com/0xAnasEzz/morphe-patches/commit/a42820724))
* **YouTube - Restore old video action bar:** "Classic Two-Rows" shows the channel and the buttons in one row on 20.26 ([c5d1d130b](https://github.com/0xAnasEzz/morphe-patches/commit/c5d1d130b))
* **YouTube - Ghost mode:** Player shows the Ghost mode button with the legacy player buttons, such as on 20.26, while Ghost mode is off ([032cdaab8](https://github.com/0xAnasEzz/morphe-patches/commit/032cdaab8))
* **YouTube Music - Downloads:** Player background is black instead of the album artwork color for downloaded songs ([1ced5f32a](https://github.com/0xAnasEzz/morphe-patches/commit/1ced5f32a))
* **YouTube Music - Jam queue sharing:** Nothing happens after connecting Jam Layer ([e9fb3d346](https://github.com/0xAnasEzz/morphe-patches/commit/e9fb3d346))

## [2.4.0-dev.11.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.11.fork.1) (2026-11-24)

### ✨ New Features

* **YouTube - Automotive layout on car displays:** Use the automotive layout on a car display (#4932) ([120c4f00d](https://github.com/0xAnasEzz/morphe-patches/commit/120c4f00d))
* **YouTube Music:** Add `Android Auto third-party apps` patch (#4931) ([4b9683df4](https://github.com/0xAnasEzz/morphe-patches/commit/4b9683df4))
* **Reddit:** Add `Glass navigation bar` patch (#5272) ([6b4d7e1a5](https://github.com/0xAnasEzz/morphe-patches/commit/6b4d7e1a5))
* **YouTube - Captions:** Add "Copy transcript" setting (#5226) ([7719fcee4](https://github.com/0xAnasEzz/morphe-patches/commit/7719fcee4))
* **YouTube - Spoof video streams:** Show "Signed in" in stats for nerds for every client that fetched the video signed in, such as TV and the web clients ([96f4cf158](https://github.com/0xAnasEzz/morphe-patches/commit/96f4cf158))
* **YouTube - Hide Shorts components:** Hide standalone Shorts cards in modern home feed layout ([decc56b77](https://github.com/0xAnasEzz/morphe-patches/commit/decc56b77))
* **YouTube:** Add `Ghost mode` patch (#5197) ([9c625c6f4](https://github.com/0xAnasEzz/morphe-patches/commit/9c625c6f4))
* **YouTube - Keyword filtering:** Add "Hide posts by keywords" setting (#5264) ([7b03c9832](https://github.com/0xAnasEzz/morphe-patches/commit/7b03c9832))

### 🐛 Bug Fixes

* **YouTube - Hide Shorts components:** Shorts are not hidden in the modern home feed layout ([827989e26](https://github.com/0xAnasEzz/morphe-patches/commit/827989e26))
* **YouTube - Glass menus:** Rows of some menus, such as the notifications menu of a channel, are not drawn as glass ([5007bbc63](https://github.com/0xAnasEzz/morphe-patches/commit/5007bbc63))
* **YouTube - Miniplayer:** Glass minimal miniplayer shows a black band beside the video while the player is dragged ([dd9c52131](https://github.com/0xAnasEzz/morphe-patches/commit/dd9c52131))
* **YouTube:** Player buttons cover the mute button of YouTube, and "Mute button" shows a second mute button ([a2d407e8c](https://github.com/0xAnasEzz/morphe-patches/commit/a2d407e8c))
* **YouTube - Playback in feeds:** Videos that play in feeds show an empty round button above the seek forward button ([8749f180b](https://github.com/0xAnasEzz/morphe-patches/commit/8749f180b))
* **YouTube - Spoof video streams:** Shorts in the regular player restart again and again with the TV, Web and Mobile Web clients ([4b6171c44](https://github.com/0xAnasEzz/morphe-patches/commit/4b6171c44))
* **YouTube - Theme:** Do not theme feed video card title background (#5276) ([7bb751c58](https://github.com/0xAnasEzz/morphe-patches/commit/7bb751c58))
* **Reddit:** Add `2026.37.0` target, update `2026.40.0` and later min Android target to Android 12L ([f415eb37d](https://github.com/0xAnasEzz/morphe-patches/commit/f415eb37d))
* **YouTube:** Player menu items show in the download quality menu ([eb62e6ac1](https://github.com/0xAnasEzz/morphe-patches/commit/eb62e6ac1))
* **YouTube:** App crashes when scrolling the player menu if menu items are hidden ([ca8077e35](https://github.com/0xAnasEzz/morphe-patches/commit/ca8077e35))
* **YouTube - Keyword filtering:** Keywords may not hide videos with card layout ([93ff52128](https://github.com/0xAnasEzz/morphe-patches/commit/93ff52128))
* **YouTube - Hide layout components:** "Hide video labels" does not hide 'Earns commission' thumbnail badge ([8c6e1ebb4](https://github.com/0xAnasEzz/morphe-patches/commit/8c6e1ebb4))
* **YouTube - Ghost mode:** Toolbar button overlaps the wide search bar and voice search button ([934fc0d29](https://github.com/0xAnasEzz/morphe-patches/commit/934fc0d29))
* **YouTube - Hide layout components:** Keyword filter does not hide collaboration videos ([05b6dfe7b](https://github.com/0xAnasEzz/morphe-patches/commit/05b6dfe7b))
* **YouTube - Theme:** Do not override video card background color ([9a2dc5031](https://github.com/0xAnasEzz/morphe-patches/commit/9a2dc5031))
* **YouTube - Video effects:** Effects are not applied to videos that A/B tests or server configs draw on a dual, GL or secure surface view (#5257) ([fac1a261f](https://github.com/0xAnasEzz/morphe-patches/commit/fac1a261f))

### 🚀 Updated App Support

* **YouTube Music:** Add experimental support for `9.47.51` ([b8e393f09](https://github.com/0xAnasEzz/morphe-patches/commit/b8e393f09))

## [2.4.0-dev.9.fork.4](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.9.fork.4) (2026-11-24)

### 🐛 Bug Fixes

* **YouTube Music - Third-party lyrics:** Fix Indic cluster wrapping, ruby elevation, glow halo, and text resize layout refresh (#5213) ([702056033](https://github.com/0xAnasEzz/morphe-patches/commit/702056033))

## [2.4.0-dev.9.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.9.fork.3) (2026-11-23)

### ✨ New Features

* **Reddit:** Add `Disable refresh on back to exit` patch (#5245) ([e66700885](https://github.com/0xAnasEzz/morphe-patches/commit/e66700885))
* **Reddit:** Add `Disable home feed auto-refresh` patch (#5244) ([208ab88da](https://github.com/0xAnasEzz/morphe-patches/commit/208ab88da))
* **Reddit:** Add `Always show Hide` patch (#5243) ([6d2c5aedf](https://github.com/0xAnasEzz/morphe-patches/commit/6d2c5aedf))
* **Reddit:** Add `Disable bottom bar auto-hide` patch (#5242) ([48f05e82b](https://github.com/0xAnasEzz/morphe-patches/commit/48f05e82b))
* **Reddit:** Add `Colorize comment indent lines` patch (#5241) ([cc034df55](https://github.com/0xAnasEzz/morphe-patches/commit/cc034df55))
* **YouTube - Navigation bar:** Add "Account switcher shortcut" setting (#5255) ([a80f177f9](https://github.com/0xAnasEzz/morphe-patches/commit/a80f177f9))
* **YouTube - Playback in feeds:** Add "Show seek buttons in feeds" setting ([f865d982d](https://github.com/0xAnasEzz/morphe-patches/commit/f865d982d))
* **YouTube Music - Navigation bar:** Add "Show Settings button" setting to the navigation bar and toolbar (#5254) ([909fcb95c](https://github.com/0xAnasEzz/morphe-patches/commit/909fcb95c))
* **Spoof video streams:** Add "Use QuackJS" setting (#5170) ([d840eb905](https://github.com/0xAnasEzz/morphe-patches/commit/d840eb905))
* **YouTube - Spoof video streams:** Add "Web" client (#5208) ([67f409e5c](https://github.com/0xAnasEzz/morphe-patches/commit/67f409e5c))
* **Reddit - Copy text:** Make post titles selectable and keep collapsing comments (#5237) ([453757b4d](https://github.com/0xAnasEzz/morphe-patches/commit/453757b4d))
* **YouTube - Wide search bar:** Show the search bar in You tab (#5228) ([d7c5aecfa](https://github.com/0xAnasEzz/morphe-patches/commit/d7c5aecfa))

### 🐛 Bug Fixes

* **YouTube - Settings:** Morphe settings entry is not translated ([2c43304d1](https://github.com/0xAnasEzz/morphe-patches/commit/2c43304d1))
* **YouTube - FlyoutUtils:** Injected menu items scroll separately from the app items in landscape ([6e77014f2](https://github.com/0xAnasEzz/morphe-patches/commit/6e77014f2))
* **YouTube - FlyoutUtils:** Injected items of the player menu in fullscreen can be cut to less than one item, hiding the items after the first ([99dc255a6](https://github.com/0xAnasEzz/morphe-patches/commit/99dc255a6))
* **YouTube - Hide layout components:** 'Visit the Community' section of the comments is shown again with "Hide community posts" ([624295fcc](https://github.com/0xAnasEzz/morphe-patches/commit/624295fcc))
* **YouTube - Downloads:** Saved videos have no seekbar thumbnails if the streams are saved from a client without storyboards ([46dfb0280](https://github.com/0xAnasEzz/morphe-patches/commit/46dfb0280))
* **Reddit - Search hidden profiles:** Make the profile search find the posts of hidden profiles (#5246) ([5bca869d6](https://github.com/0xAnasEzz/morphe-patches/commit/5bca869d6))
* **Reddit - Download all from gallery:** Dialog is not shown after leaving the media viewer (#5249) ([f9d64660e](https://github.com/0xAnasEzz/morphe-patches/commit/f9d64660e))
* **Reddit:** Fix fingerprints that match more than one method ([9c3948c0d](https://github.com/0xAnasEzz/morphe-patches/commit/9c3948c0d))
* **YouTube - Snackbar:** Fix ambiguous snackbar display fingerprint ([efc2110d2](https://github.com/0xAnasEzz/morphe-patches/commit/efc2110d2))

### 🚀 Updated App Support

* **YouTube:** Add experimental support for `21.47.483` ([4dd89a357](https://github.com/0xAnasEzz/morphe-patches/commit/4dd89a357))

## [2.4.0-dev.9.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.9.fork.2) (2026-11-23)

### ✨ New Features

* **YouTube - Search comments:** Rename patch to `Comment search` ([03678e7d9](https://github.com/0xAnasEzz/morphe-patches/commit/03678e7d9))
* **YouTube - Hide layout components:** Add `View count filter` (#5227) ([3da0c214d](https://github.com/0xAnasEzz/morphe-patches/commit/3da0c214d))

### 🐛 Bug Fixes

* **Reddit - Collapse all comments:** App crash on clicking collpase button (#5233) ([60ca47084](https://github.com/0xAnasEzz/morphe-patches/commit/60ca47084))

## [2.4.0-dev.9.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.9.fork.1) (2026-11-23)

### ✨ New Features

* **YouTube - Hide layout components:** Add "Hide 'Visit the Community' section" setting for comments ([8e6863898](https://github.com/0xAnasEzz/morphe-patches/commit/8e6863898))
* **Reddit:** Add `Hide People also search for section` patch (#5225) ([c713ce4ae](https://github.com/0xAnasEzz/morphe-patches/commit/c713ce4ae))
* **Reddit:** Add `Collapse all comments` patch (#5217) ([986025cdc](https://github.com/0xAnasEzz/morphe-patches/commit/986025cdc))
* **Reddit:** Add `Enable debugging` patch (#5201) ([9b0bf3e34](https://github.com/0xAnasEzz/morphe-patches/commit/9b0bf3e34))
* **YouTube:** Add `Playlist search` patch (#5200) ([2969e39cb](https://github.com/0xAnasEzz/morphe-patches/commit/2969e39cb))
* **YouTube:** Add replay slower button and swipe (#5006) ([0e240efb2](https://github.com/0xAnasEzz/morphe-patches/commit/0e240efb2))
* **YouTube - Hold gesture:** Add a launcher that opens with a drag up (#5134) ([a1bc93ae0](https://github.com/0xAnasEzz/morphe-patches/commit/a1bc93ae0))

### 🔧 Improvements

* **YouTube - Ambient mode:** Draw the light of Enhanced Ambient mode with OpenGL ES (#5222) ([b37f7b29b](https://github.com/0xAnasEzz/morphe-patches/commit/b37f7b29b))
* **YouTube - Ambient mode:** Draw the light of Enhanced Ambient mode on one surface (#5221) ([3d3462d42](https://github.com/0xAnasEzz/morphe-patches/commit/3d3462d42))

### 🐛 Bug Fixes

* **YouTube Music - Downloads:** Save songs with Opus audio by default (#5224) ([c9c572b94](https://github.com/0xAnasEzz/morphe-patches/commit/c9c572b94))
* **YouTube Music - Hide ads:** Hide Premium promotion under menu Download button (#5207) ([2c46ef81a](https://github.com/0xAnasEzz/morphe-patches/commit/2c46ef81a))
* **YouTube Music - Android Auto:** Home screen shows "No items" on startup (#5159) ([bd4c6040d](https://github.com/0xAnasEzz/morphe-patches/commit/bd4c6040d))
* **YouTube Music - Spoof video streams:** Android Auto shows "Could not load your selection" when Music is closed (#5198) ([2ff116408](https://github.com/0xAnasEzz/morphe-patches/commit/2ff116408))
* **YouTube - Ambient mode:** Enhanced Ambient mode leaves the comment box black and flashes black when a panel closes on wide screens (#5219) ([b395b0cc3](https://github.com/0xAnasEzz/morphe-patches/commit/b395b0cc3))
* **YouTube - Navigation bar:** Empty bar shows behind the navigation bar while it auto-hides on scroll ([7652268e2](https://github.com/0xAnasEzz/morphe-patches/commit/7652268e2))

## [2.4.0-dev.8.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.8.fork.3) (2026-11-23)

### ✨ New Features

* **Reddit:** Add `Download all from gallery` patch (#5193) ([f317c6d12](https://github.com/0xAnasEzz/morphe-patches/commit/f317c6d12))
* **Reddit:** Add `Full-screen reply` patch (#5191) ([1425fe60a](https://github.com/0xAnasEzz/morphe-patches/commit/1425fe60a))
* **Reddit:** Add `Swipe up for comments` patch (#5190) ([55242e30a](https://github.com/0xAnasEzz/morphe-patches/commit/55242e30a))
* **Reddit:** Add `Private browsing mode` patch (#5161) ([6d007728d](https://github.com/0xAnasEzz/morphe-patches/commit/6d007728d))
* **Reddit:** Add `Home feed tabs` patch (#5192) ([e949b860a](https://github.com/0xAnasEzz/morphe-patches/commit/e949b860a))
* **Reddit:** Add `AutoModerator comments` patch (#5156) ([8e8de8b09](https://github.com/0xAnasEzz/morphe-patches/commit/8e8de8b09))
* **Reddit:** Add `Keep media viewer in subreddit` patch (#5155) ([85c153e5f](https://github.com/0xAnasEzz/morphe-patches/commit/85c153e5f))
* **Reddit - Post side panel:** Drag the edge of the panel to resize it (#5152) ([7507f1c33](https://github.com/0xAnasEzz/morphe-patches/commit/7507f1c33))

### 🐛 Bug Fixes

* **Youtube Music - Android Auto:** Fix crash when opening Settings (#5153) ([968c0da6e](https://github.com/0xAnasEzz/morphe-patches/commit/968c0da6e))
* **YouTube / YouTube Music - Video effects:** Show a clear error when pasted effect code is cut off ([7070ba719](https://github.com/0xAnasEzz/morphe-patches/commit/7070ba719))

## [2.4.0-dev.8.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.8.fork.2) (2026-11-22)

### ✨ New Features

* **YouTube - Ambient mode:** Show the light of Enhanced Ambient mode behind the comments panel of fullscreen (#5194) ([954f974fe](https://github.com/0xAnasEzz/morphe-patches/commit/954f974fe))
* **YouTube:** Add `Return YouTube Username` patch (#5173) ([f05bb2048](https://github.com/0xAnasEzz/morphe-patches/commit/f05bb2048))
* **Reddit:** Add `Search hidden profiles` patch (#5189) ([03b54000d](https://github.com/0xAnasEzz/morphe-patches/commit/03b54000d))
* **YouTube / YouTube Music - Video effects:** Edit an effect by long pressing in the effect list dialog ([af5475dca](https://github.com/0xAnasEzz/morphe-patches/commit/af5475dca))
* **Reddit:** Add `Hide Related Posts section` patch (#5181) ([6bbd8812c](https://github.com/0xAnasEzz/morphe-patches/commit/6bbd8812c))
* **YouTube:** Add `Reverse playlist autoplay` patch and "Reverse order" setting for "Play all" patch (#5171) ([0d7a76d8f](https://github.com/0xAnasEzz/morphe-patches/commit/0d7a76d8f))
* **GmsCore support:** Universal GNP / Chime push notification registration support (#5145) ([65f742fa5](https://github.com/0xAnasEzz/morphe-patches/commit/65f742fa5))

### 🐛 Bug Fixes

* **YouTube - Ambient mode:** Compute the light of Enhanced Ambient mode with less work (#5186) ([91dd6e6db](https://github.com/0xAnasEzz/morphe-patches/commit/91dd6e6db))
* **Youtube Music - Android Auto:** Fix empty For You card (#5175) ([eb7f123de](https://github.com/0xAnasEzz/morphe-patches/commit/eb7f123de))

## [2.4.0-dev.8.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.8.fork.1) (2026-11-22)

### ✨ New Features

* **YouTube / YouTube Music:** Add `Video effects` patch (#5137) ([f9dbc7796](https://github.com/0xAnasEzz/morphe-patches/commit/f9dbc7796))
* **Disable DRC audio:** Disable the DRC version of the audio, and add "Disable loudness normalization" setting (#5131) ([7f7bbdf84](https://github.com/0xAnasEzz/morphe-patches/commit/7f7bbdf84))
* **YouTube Music - Third-party lyrics:** Add offline Kuromoji romanizer, custom font upload, inline share editor, separate cache clearing, and romaji/CJK sweep fixes (#5072) ([58074f6c7](https://github.com/0xAnasEzz/morphe-patches/commit/58074f6c7))
* **YouTube Music:** Add `Glass menus` patch (#5123) ([f691df66b](https://github.com/0xAnasEzz/morphe-patches/commit/f691df66b))
* **YouTube:** Add `Glass menus` patch (#5107) ([ed52a0dda](https://github.com/0xAnasEzz/morphe-patches/commit/ed52a0dda))
* **YouTube  Music:** Add `Apple Music animated artwork` patch (#5082) ([a48adbee3](https://github.com/0xAnasEzz/morphe-patches/commit/a48adbee3))
* **YouTube:** Add `Hold gesture` patch (#5099) ([0e899ed49](https://github.com/0xAnasEzz/morphe-patches/commit/0e899ed49))
* **YouTube - Hide layout components:** Add "Hide Topics" setting (#5097) ([e0fb5e3e5](https://github.com/0xAnasEzz/morphe-patches/commit/e0fb5e3e5))
* **YouTube - Hide layout components:** Add "Hide Badges", "Hide 'Liked videos'" and "Hide 'Watch later'" settings for the You tab ([a67178893](https://github.com/0xAnasEzz/morphe-patches/commit/a67178893))
* **Reddit - Hide post buttons:** "Hide Award button" also hides the Award button of comments ([c02951aa3](https://github.com/0xAnasEzz/morphe-patches/commit/c02951aa3))
* **YouTube Music:** Add `Sonos Cast` patch (#4891) ([b7605075b](https://github.com/0xAnasEzz/morphe-patches/commit/b7605075b))

### 🐛 Bug Fixes

* **YouTube Music - Enable audio/video switch:** Use the album of a music video to find its exact song ([c0b083f87](https://github.com/0xAnasEzz/morphe-patches/commit/c0b083f87))
* **YouTube Music - Play album songs:** Replace album music videos with their songs in the queue (#5141) ([dd4c2f00d](https://github.com/0xAnasEzz/morphe-patches/commit/dd4c2f00d))
* **YouTube - Glass menus:** Draw the glass only on the panel of a bottom sheet (#5128) ([ece07e2c9](https://github.com/0xAnasEzz/morphe-patches/commit/ece07e2c9))
* **YouTube - DeArrow:** Elements are mounted again entirely when a still image or DeArrow thumbnail is not available, instead of loading only the thumbnail again (#4966) ([e2b96b55b](https://github.com/0xAnasEzz/morphe-patches/commit/e2b96b55b))
* **YouTube - DeArrow:** Thumbnail keeps the previous branding after tapping the DeArrow icon, as the element is mounted again before it's laid out again ([4aaadacd0](https://github.com/0xAnasEzz/morphe-patches/commit/4aaadacd0))
* **YouTube:** Feed stutters when the titles loaded meanwhile are laid out again, as their layout is calculated on the main thread (#4966) ([3f02ea1cd](https://github.com/0xAnasEzz/morphe-patches/commit/3f02ea1cd))
* **YouTube:** Feed stutters while scrolling fast, as the titles loaded meanwhile are laid out again during the fling and all in the same frame (#4966) ([f5ee3968b](https://github.com/0xAnasEzz/morphe-patches/commit/f5ee3968b))
* **YouTube Music - Theme:** Playlist header ends in a hard black edge with a non-black background ([9ab4dcbc5](https://github.com/0xAnasEzz/morphe-patches/commit/9ab4dcbc5))
* **YouTube - Download post images:** Download button and menu item are missing on posts with a short text or without text (#4066) ([6b8be0f63](https://github.com/0xAnasEzz/morphe-patches/commit/6b8be0f63))
* **YouTube - Navigation bar:** Live chat scroll to bottom button stays half visible with the glass or translucent navigation bar (#5100) ([1f47abdbb](https://github.com/0xAnasEzz/morphe-patches/commit/1f47abdbb))
* **YouTube - Navigation bar:** Navigation bar does not auto-hide while scrolling when the miniplayer is shown (#4432) ([db91dbeba](https://github.com/0xAnasEzz/morphe-patches/commit/db91dbeba))
* **YouTube & YouTube Music - Glass menus:** Hide new Litho fills before they are drawn (#5130) ([1ea74d705](https://github.com/0xAnasEzz/morphe-patches/commit/1ea74d705))
* **Reddit - Feed auto-scroll:** Patching fails with Reddit 2026.24.0 and older ([41650c4b3](https://github.com/0xAnasEzz/morphe-patches/commit/41650c4b3))
* **YouTube Music - Navigation bar:** "Hide 'Ask Music' button" does not hide the button in the player, miniplayer and fullscreen (#5120) ([9ae8dd69a](https://github.com/0xAnasEzz/morphe-patches/commit/9ae8dd69a))
* **YouTube Music - Glass miniplayer:** Miniplayer missing album artwork (#5117) ([6af6775c7](https://github.com/0xAnasEzz/morphe-patches/commit/6af6775c7))
* **YouTube Music - Remember video quality:** Default quality is used about 10 seconds after a track starts (#5109) ([7531b56ae](https://github.com/0xAnasEzz/morphe-patches/commit/7531b56ae))
* **YouTube Music - Remember video quality:** Videos with only low quality VP9 play at 360p with no quality menu (#5108) ([ac829a2fe](https://github.com/0xAnasEzz/morphe-patches/commit/ac829a2fe))
* **YouTube - Hide layout components:** Keyword filter does not hide videos with fancy text titles ([5f5609b87](https://github.com/0xAnasEzz/morphe-patches/commit/5f5609b87))
* **YouTube - Add to queue:** Handle Play next in queue on playlist pages for native queue (#5088) ([033d4b56d](https://github.com/0xAnasEzz/morphe-patches/commit/033d4b56d))
* **YouTube - Navigation bar:** Navigation bar does not auto-hide while scrolling on accounts whose app controllers never hide it (#4432) ([e1a024896](https://github.com/0xAnasEzz/morphe-patches/commit/e1a024896))
* **YouTube - Restore original titles:** Titles stay loading or are not restored after the app is opened again from the background ([3863119f6](https://github.com/0xAnasEzz/morphe-patches/commit/3863119f6))
* **YouTube - DeArrow:** Thumbnails that failed to load are not loaded again when the connection comes back while the app is in the background ([b9a8094fb](https://github.com/0xAnasEzz/morphe-patches/commit/b9a8094fb))
* **YouTube - Restore original titles:** Title of the previous video is shown when the next video of a playlist plays before its video ID is known ([a1a2dc821](https://github.com/0xAnasEzz/morphe-patches/commit/a1a2dc821))
* **YouTube:** Video ID is not updated when the next video of a playlist plays in the background ([c35d12c4e](https://github.com/0xAnasEzz/morphe-patches/commit/c35d12c4e))
* **YouTube - Navigation bar:** Navigation bar does not auto-hide while scrolling on accounts whose feed pages do not enable it (#4432) ([dfb784e4d](https://github.com/0xAnasEzz/morphe-patches/commit/dfb784e4d))
* **YouTube - Player controls:** Old player buttons show over the overlay buttons on 21.47 ([040df4397](https://github.com/0xAnasEzz/morphe-patches/commit/040df4397))
* **YouTube - Litho filter:** Elements that the element hooks hide, such as the YouTube Premium promotions, leave empty cells in the tablet feed (#5012) ([358afd0ac](https://github.com/0xAnasEzz/morphe-patches/commit/358afd0ac))
* **YouTube - Hide layout components:** Hide new type of community posts ([7ce7538b8](https://github.com/0xAnasEzz/morphe-patches/commit/7ce7538b8))
* **YouTube:** Feed stutters while scrolling, as the element hooks run twice for each loaded element (#5096) ([6db505e22](https://github.com/0xAnasEzz/morphe-patches/commit/6db505e22))
* **YouTube:** Feed stutters while scrolling, as the titles and thumbnails loaded meanwhile lay out and mount again all the shown elements ([2283c7afe](https://github.com/0xAnasEzz/morphe-patches/commit/2283c7afe))
* **YouTube:** Update tab selected fingerprint to match more app versions ([4c7f60178](https://github.com/0xAnasEzz/morphe-patches/commit/4c7f60178))
* **YouTube:** Feed thumbnail badges take a text below the thumbnail for the duration badge, and are missing on the rows of a list, on screens with a high display density ([5617a08b0](https://github.com/0xAnasEzz/morphe-patches/commit/5617a08b0))
* **YouTube Music - Change start page:** Subscriptions start page is sometimes blank on `9.26+` ([0c5353a00](https://github.com/0xAnasEzz/morphe-patches/commit/0c5353a00))
* **YouTube - Return YouTube Dislike:** Feed thumbnail like count of a grid of Shorts is shown below the thumbnail, and twice on the left Short, when a Short at the right has a channel name in capital letters (#5070) ([6896cbe49](https://github.com/0xAnasEzz/morphe-patches/commit/6896cbe49))
* **YouTube - Restore old video action bar:** "Classic One-Row" shows two rows and comments do not load GIFs on 20.26 (#5068) ([5007b0a24](https://github.com/0xAnasEzz/morphe-patches/commit/5007b0a24))
* **YouTube:** Location setting changes back to the country of the device after leaving YouTube settings (#5071) (#5080) ([efff3b32c](https://github.com/0xAnasEzz/morphe-patches/commit/efff3b32c))
* **YouTube:** Subscriptions settings are not used with the layout that shows Subscriptions as a tab at the top of Home ([045c3e521](https://github.com/0xAnasEzz/morphe-patches/commit/045c3e521))

## [2.4.0-dev.5.fork.5](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.5.fork.5) (2026-11-22)

### ✨ New Features

* **Reddit:** Add `Hide 'Videos for you' shelf` patch (#5074) ([125173a31](https://github.com/0xAnasEzz/morphe-patches/commit/125173a31))

### 🐛 Bug Fixes

* **Clone app:** Fix invalid package names instead of rejecting them ([12b43baaf](https://github.com/0xAnasEzz/morphe-patches/commit/12b43baaf))
* **Spoof video streams:** Playback freezes if the server redirects a stream range with a SABR error (#5073) ([29f57c477](https://github.com/0xAnasEzz/morphe-patches/commit/29f57c477))

### 🚀 Updated App Support

* **Reddit:** Add experimental support for `2026.47.0` (#5075) ([681d03e75](https://github.com/0xAnasEzz/morphe-patches/commit/681d03e75))

## [2.4.0-dev.5.fork.4](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.5.fork.4) (2026-11-22)

### ✨ New Features

* **YouTube Music - Downloads:** Export albums and playlists to their own folders ([0164aac36](https://github.com/0xAnasEzz/morphe-patches/commit/0164aac36))
* **YouTube Music - Downloads:** Include album artwork in exported music (#5048) ([e21d57b19](https://github.com/0xAnasEzz/morphe-patches/commit/e21d57b19))
* **YouTube - Navigation bar:** Restore the toolbar Cast button hidden by YouTube, and add "Hide Cast button" and "Hide Companion button" toolbar settings (#5034) ([b88a6c195](https://github.com/0xAnasEzz/morphe-patches/commit/b88a6c195))
* **Reddit:** Add `Hide post buttons` patch (#5022) ([9f79c5797](https://github.com/0xAnasEzz/morphe-patches/commit/9f79c5797))
* **Reddit:** Add `Hide home tabs` patch and support 2026.40.0+ in `Disable modern home` (#5044) ([1ee6efe55](https://github.com/0xAnasEzz/morphe-patches/commit/1ee6efe55))

### 🐛 Bug Fixes

* **YouTube - Ambient mode:** Enhanced Ambient mode shows the chat through the poll of a live chat (#5063) ([7754b92c4](https://github.com/0xAnasEzz/morphe-patches/commit/7754b92c4))
* **YouTube:** Settings applied only after a restart do not show the restart dialog when changed, such as the order of the navigation buttons, sliders, colors and the settings of the same groups ([7c4b58148](https://github.com/0xAnasEzz/morphe-patches/commit/7c4b58148))
* **YouTube:** DeArrow titles and Return YouTube Dislike feed counts stay missing or loading for minutes after the connection comes back (#5061) (#5062) ([c2ab61662](https://github.com/0xAnasEzz/morphe-patches/commit/c2ab61662))
* **YouTube - Video quality:** Selected quality plays only after the buffered video on 21.17 - 21.24 (#5053) ([131c4b991](https://github.com/0xAnasEzz/morphe-patches/commit/131c4b991))
* **YouTube - Translate live chat:** Translations of a busy chat arrive many seconds late (#4553) ([ebb5248a9](https://github.com/0xAnasEzz/morphe-patches/commit/ebb5248a9))
* **YouTube - Ambient mode:** Enhanced Ambient mode shows static next to the camera cutout on the way from fullscreen to the miniplayer (#5058) ([5c60c244b](https://github.com/0xAnasEzz/morphe-patches/commit/5c60c244b))
* **YouTube - Miniplayer:** Glass miniplayer adds another scroll listener every time its glass is made again ([f90c925b2](https://github.com/0xAnasEzz/morphe-patches/commit/f90c925b2))
* **YouTube - Hide layout components:** "Hide video labels" hides the rows of the player menu and of the "Save to" sheet that have a badge, as it was not limited to the labels of the videos (#4761) ([a2eba3673](https://github.com/0xAnasEzz/morphe-patches/commit/a2eba3673))
* **YouTube - Hide Shorts components:** The feed stutters while scrolling fast, as the buffer of every nested component of a video is searched for Shorts thumbnails (#4966) ([fb3076096](https://github.com/0xAnasEzz/morphe-patches/commit/fb3076096))
* **YouTube - Hide layout components:** AI channel filter misses listed channels on Home, when the tag after the channel path in the element is a letter or a digit (#5010) ([e4bd5aa0e](https://github.com/0xAnasEzz/morphe-patches/commit/e4bd5aa0e))
* **YouTube Music - Third-party lyrics:** Reject unrelated local lyric files (#4947) ([b811b5d84](https://github.com/0xAnasEzz/morphe-patches/commit/b811b5d84))
* **YouTube Music - Downloads:** In-app export menu item is not always shown for albums (#5043) ([a939eb0d5](https://github.com/0xAnasEzz/morphe-patches/commit/a939eb0d5))
* **YouTube - Return YouTube Dislike:** Feed thumbnail like count blinks as loading on every card while the API limits the requests (#5021) ([11b0668c2](https://github.com/0xAnasEzz/morphe-patches/commit/11b0668c2))
* **YouTube:** App crashes on 21.28 - 21.31 when a delayed ping is sent, such as when opening a Short (#5032) ([06f4c8f4e](https://github.com/0xAnasEzz/morphe-patches/commit/06f4c8f4e))
* **YouTube - Save to Watch later:** Item shows in the menus of feed videos, also if their save item is hidden by Hide feed flyout menu (#5031) ([72dc3eaae](https://github.com/0xAnasEzz/morphe-patches/commit/72dc3eaae))

## [2.4.0-dev.5.fork.3](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.5.fork.3) (2026-11-22)

### ✨ New Features

* **YouTube - Custom branding:** 🍴 Add 'Music dark' app icon ([84fb88ec7](https://github.com/0xAnasEzz/morphe-patches/commit/84fb88ec7))

## [2.4.0-dev.5.fork.2](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.5.fork.2) (2026-11-22)

### ✨ New Features

* 🍴 Show as Anas Patches with the GitHub profile picture in Morphe Manager ([145d518fd](https://github.com/0xAnasEzz/morphe-patches/commit/145d518fd))

## [2.4.0-dev.5.fork.1](https://github.com/0xAnasEzz/morphe-patches/releases/tag/v2.4.0-dev.5.fork.1) (2026-11-19)

### ✨ New Features

* **YouTube - Custom branding:** 🍴 Add 'Play dark' app icon ([64fbad541](https://github.com/0xAnasEzz/morphe-patches/commit/64fbad541))
* **YouTube - Navigation bar:** Long press the Settings button to open the other settings ([b43b6568c](https://github.com/0xAnasEzz/morphe-patches/commit/b43b6568c))
* List contributors for all time, 6 months, 3 months ([9335e4927](https://github.com/0xAnasEzz/morphe-patches/commit/9335e4927))
* **Reddit:** Add `Open system share sheet` patch (#5004) ([5deaef1e9](https://github.com/0xAnasEzz/morphe-patches/commit/5deaef1e9))
* **Reddit:** Add `Hide interactive posts` patch (#4990) ([cd42ad763](https://github.com/0xAnasEzz/morphe-patches/commit/cd42ad763))
* **YouTube Music:** Add `Disable swipe to change track` patch (#4982) ([551b7980a](https://github.com/0xAnasEzz/morphe-patches/commit/551b7980a))
* **YouTube Music - Hide buttons:** Add "Hide 'Ask Music' button" setting and Toolbar screen (#4981) ([4fc323f54](https://github.com/0xAnasEzz/morphe-patches/commit/4fc323f54))
* **Reddit:** Add `Post side panel` patch (#4978) ([2e5599d1a](https://github.com/0xAnasEzz/morphe-patches/commit/2e5599d1a))
* **Reddit:** Add `Feed auto-scroll` patch (#4958) ([7014677db](https://github.com/0xAnasEzz/morphe-patches/commit/7014677db))
* **YouTube Music:** Add `Queue likes filter` patch (#4929) ([93a93cfc8](https://github.com/0xAnasEzz/morphe-patches/commit/93a93cfc8))
* **Reddit:** Add `Tablet grid feed` patch (#4923) ([c25d4ef52](https://github.com/0xAnasEzz/morphe-patches/commit/c25d4ef52))
* **Reddit:** Add `Share post content` patch (#4916) ([306165b83](https://github.com/0xAnasEzz/morphe-patches/commit/306165b83))
* **YouTube:** Add `Android Auto parked app mode` patch (#4930) ([2ed659c62](https://github.com/0xAnasEzz/morphe-patches/commit/2ed659c62))
* **YouTube Music - Third-party lyrics:** Add smooth word sweep, inactive blur, relaxed scroll, duet alignment, section pill redesign, and fix sync and toggle lag (#4866) ([0900b8896](https://github.com/0xAnasEzz/morphe-patches/commit/0900b8896))
* **YouTube - DeArrow:** Add "Clean up titles" setting (#4959) ([36466e1b0](https://github.com/0xAnasEzz/morphe-patches/commit/36466e1b0))
* **YouTube - Navigation bar:** Add glass navigation bar edge and bottom margin settings (#4975) ([96b7181d8](https://github.com/0xAnasEzz/morphe-patches/commit/96b7181d8))
* **YouTube - Feed video actions:** Keep the thumbnail badges and buttons over the inline preview (#4973) ([068e9d40e](https://github.com/0xAnasEzz/morphe-patches/commit/068e9d40e))
* **Reddit:** Add `Flair filters` patch (#4868) ([a0808b73c](https://github.com/0xAnasEzz/morphe-patches/commit/a0808b73c))
* **YouTube:** Add `Ungroup notifications` patch (#4896) ([659cba454](https://github.com/0xAnasEzz/morphe-patches/commit/659cba454))

### 🐛 Bug Fixes

* **Disable Play Store updates:** Show original version code in Morphe crash logs ([d05979964](https://github.com/0xAnasEzz/morphe-patches/commit/d05979964))
* **Disable Play Store updates:** Keep original version code for Morphe extension code ([6dc03f37c](https://github.com/0xAnasEzz/morphe-patches/commit/6dc03f37c))
* **YouTube - Navigation bar:** Update availability of Create and Notifications button settings when swapped ([c4089c28b](https://github.com/0xAnasEzz/morphe-patches/commit/c4089c28b))
* **YouTube Music - Crossfade:** Disable the settings if the spoof client does not support crossfade, and show which client to use ([2e5bada2f](https://github.com/0xAnasEzz/morphe-patches/commit/2e5bada2f))
* **YouTube - Feed view count:** Badge shown on a Home card that already shows the view count as a text of its own, after the video is loaded in another list ([56ec044aa](https://github.com/0xAnasEzz/morphe-patches/commit/56ec044aa))
* **Reddit - Feed auto-scroll:** Button shows over the search screen (#4995) ([538b2c93e](https://github.com/0xAnasEzz/morphe-patches/commit/538b2c93e))
* **YouTube - Return YouTube Dislike:** Feed thumbnail like count of a card that shows the view count as a text of its own waits until the card is almost fully shown ([e7e31230e](https://github.com/0xAnasEzz/morphe-patches/commit/e7e31230e))
* **YouTube:** The feed stutters while a new page loads, as the elements of the videos are analyzed on the main thread (#4966) ([2afb249d8](https://github.com/0xAnasEzz/morphe-patches/commit/2afb249d8))
* **YouTube:** The feed stutters while scrolling fast with the patches that change the feed cards (#4966) ([4dd04d914](https://github.com/0xAnasEzz/morphe-patches/commit/4dd04d914))
* **YouTube - Litho filter:** Filtered cards leave empty cells in the tablet feed and draw the next card or shelf at the wrong width (#5012) ([6ec006a40](https://github.com/0xAnasEzz/morphe-patches/commit/6ec006a40))
* **YouTube - Restore old video action bar:** Like and dislike buttons have no icon on tablets, and buttons without an icon get one with every layout ([81922fe53](https://github.com/0xAnasEzz/morphe-patches/commit/81922fe53))
* **YouTube - Playback speed:** Music videos played from the downloads keep the default speed ([8efb54c09](https://github.com/0xAnasEzz/morphe-patches/commit/8efb54c09))
* **YouTube - Hide layout components:** AI channel filter misses listed channels whose handle differs in case or has non-ASCII characters ([2263cbe9a](https://github.com/0xAnasEzz/morphe-patches/commit/2263cbe9a))
* **YouTube - Translate posts:** Translate item shows in the menus of some videos ([1a243091b](https://github.com/0xAnasEzz/morphe-patches/commit/1a243091b))
* **YouTube Music - Change miniplayer color:** Do not color the miniplayer gray on a cold start ([799c7cdcb](https://github.com/0xAnasEzz/morphe-patches/commit/799c7cdcb))
* **YouTube - DeArrow:** Make the title icon easier to tap ([615077d03](https://github.com/0xAnasEzz/morphe-patches/commit/615077d03))
* **YouTube Music - Third-party lyrics:** Add local TTML song search and display, fix agent name tag alignment (#4989) ([c1485256e](https://github.com/0xAnasEzz/morphe-patches/commit/c1485256e))
* **Reddit - Settings:** Match the About page to the app background ([efd5f757f](https://github.com/0xAnasEzz/morphe-patches/commit/efd5f757f))
* **YouTube Music - Hide ads:** Hide ad overlay while casting ([14eccbf95](https://github.com/0xAnasEzz/morphe-patches/commit/14eccbf95))
* **YouTube - Navigation bar:** Glass navigation bar is taller with the bottom margin and system navigation buttons or gesture handle (#4991) ([abf73cd43](https://github.com/0xAnasEzz/morphe-patches/commit/abf73cd43))
* **YouTube - Hide layout components:** Hide a new type of survey ([f8987445c](https://github.com/0xAnasEzz/morphe-patches/commit/f8987445c))
* **YouTube - Force original audio:** Shorts keep playing the dubbed audio track ([6c1c47527](https://github.com/0xAnasEzz/morphe-patches/commit/6c1c47527))
* **YouTube Music - Change miniplayer color:** Miniplayer keeps the album color after dismissing the queue ([f60b4d112](https://github.com/0xAnasEzz/morphe-patches/commit/f60b4d112))
* **YouTube - Restore old video action bar:** Save button in the More menu of the action bar has no icon ([e1608cd60](https://github.com/0xAnasEzz/morphe-patches/commit/e1608cd60))
* **YouTube - Autoplay control:** Old player button does not respond to taps, which hide the player controls instead ([99103440e](https://github.com/0xAnasEzz/morphe-patches/commit/99103440e))
* **YouTube - Open system share sheet:** In-app share sheet opens for videos made for kids ([f44dac3ab](https://github.com/0xAnasEzz/morphe-patches/commit/f44dac3ab))
* **YouTube - Translate posts:** Translated text is smaller than the original text (#4972) ([82c50c30f](https://github.com/0xAnasEzz/morphe-patches/commit/82c50c30f))
* **YouTube - Navigation bar:** Glass navigation bar buttons are pushed out of the capsule in incognito mode (#4971) ([73fbfde66](https://github.com/0xAnasEzz/morphe-patches/commit/73fbfde66))
* **YouTube - Spoof video streams:** Mobile Web client waits up to 24 seconds before playing videos with ads ([f0014c44e](https://github.com/0xAnasEzz/morphe-patches/commit/f0014c44e))
* **YouTube - Spoof video streams:** Playback starts slower and reports a playback error for each video with replaced SABR streams ([4aedb185a](https://github.com/0xAnasEzz/morphe-patches/commit/4aedb185a))
* **YouTube - Spoof video streams:** Mobile Web client shows overlapping frames when a live stream starts and fails the playback after seeking back ([ef1a5ff0c](https://github.com/0xAnasEzz/morphe-patches/commit/ef1a5ff0c))
* **YouTube - Spoof video streams:** Mobile Web client plays the previous live stream after switching to another live stream or video ([46b7b622b](https://github.com/0xAnasEzz/morphe-patches/commit/46b7b622b))
* **YouTube - Ambient mode:** Enhanced Ambient mode shows the video through a panel that is dragged up over the player ([343e2c0f3](https://github.com/0xAnasEzz/morphe-patches/commit/343e2c0f3))
* **YouTube - Spoof video streams:** SABR clients buffer far more media ahead than the app player config allows, which can run the app out of memory on long videos ([e1eaba5d9](https://github.com/0xAnasEzz/morphe-patches/commit/e1eaba5d9))
