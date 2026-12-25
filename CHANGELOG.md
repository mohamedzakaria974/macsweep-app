# Changelog

Versions follow [Semantic Versioning](https://semver.org).

## 1.13.0

### Added
- Translator in the command bar: type `translate good morning to arabic`. The answer appears as you type and Return copies it. Translation is done by macOS on the Mac itself (macOS 15 or later); your second language is set on the Command Bar page.
- Ask AI can use OpenAI, Google Gemini or a local Ollama model as well as Claude. Each service has its own key and model, and Load Models lists what the service offers.
- Students pay half for Pro: the Plans page has a button to ask for it.

### Changed
- Clipboard history, snippets and window management are now part of the Free plan.
- Business is priced per user, with one Mac for each user, instead of a flat price for up to 5 Macs.

## 1.12.1

### Changed
- A license locked to Macs uses a new key format (`MSWP2`), so versions from before the lock refuse it instead of ignoring the lock. A locked key issued with the 1.12.0 tool must be issued again.

## 1.12.0

### Added
- Licenses can be locked to specific Macs. Each Mac has a device code, shown on the Plans and About pages, in Email Support and in `sweep license`; a license issued with `--device` works only on those Macs and is refused elsewhere with a clear message.
- `macsweep-license issue --device <code>[,<code>...]`, and `inspect` shows which Macs a key is locked to.

Keys issued before this version are not locked and keep working on any Mac.

## 1.11.2

### Changed
- Help answers new questions: updating, what happens when a license ends, and themes.
- The README, both guides and the architecture notes describe the app as it is now.
- The website has an icon in the browser tab.

## 1.11.1

### Changed
- The Full Disk Access notice explains what to do when the switch already looks on in System Settings.

## 1.11.0

### Added
- License reminders: a notification a week before a license ends, a day before, and when it has ended. In the last week the sidebar shows the days left.
- MacSweep > About MacSweep opens a small About window with the version, your plan and the support address. The full About page stays in the sidebar.

## 1.10.0

### Added
- The command bar has a glass background on macOS 26 and later, Frosted or Clear (Settings > Appearance). Older systems keep the blurred background.
- A theme setting: Light, Dark or Match System (Settings > Appearance).
- An About page with the version, your plan, this Mac's details, update checks and a support contact. Email Support starts a message with the details filled in. Also under MacSweep > About MacSweep.

## 1.9.1

### Changed
- The website and the downloads are published to a separate public repository, and the app looks for updates there.

## 1.9.0

### Added
- Built-in updates: MacSweep checks the website for a new version when it starts, and Settings > Updates installs it and relaunches. Because the app downloads the update itself, macOS does not show its "not verified" message again.
- An option to install new versions automatically.

## 1.8.2

### Changed
- Website: a new dark landing page with an animated command bar and dock, a feature grid, things to type, plans and collapsible release notes.
- Guides: the user guide covers the dock's widgets, Power & Network and what each plan includes; the developer guide covers launch arguments, dock widgets and how features map to plans. Help and Settings describe the dock's widgets.

## 1.8.1

### Changed
- MacSweep Dock is easier on the eyes: rings are soft white while a reading is normal and turn amber or red only when it needs a look, the Bar and Scan buttons are muted, and captions are lighter.

## 1.8.0

### Added
- MacSweep Dock widgets: Battery (this Mac and connected devices), Network (live download and upload rate), Timer (countdown of the running timer) and Command Bar (opens the bar, shows what you copied last).
- Settings > MacSweep Dock lets you choose which widgets the edge dock shows. The dock grows or shrinks to fit, with tighter spacing on small screens.

## 1.7.0

### Added
- Licenses no longer need typing: click the `macsweep://activate` link from the purchase email, double-click the `.macsweeplicense` file, or drop it on the Plans page. Typing a key is still possible.
- `macsweep-license issue --output <name>` writes the license file and prints the activation link.
- Help: a command bar guide with examples and shortcuts, and answers about licenses, the trial and permissions.
- A user guide and a developer guide in `docs/`, and a website in `website/` with the download, plans and release notes.

### Changed
- The release download is named after its version, such as `MacSweep-1.7.0.dmg`.

## 1.6.0

### Added
- Power & Network page: the battery of this Mac, with cycle count and remaining capacity, and of connected Bluetooth devices such as AirPods, a mouse or a keyboard.
- Network facts (address, router, DNS servers) and tools: ping, DNS look-up, speed test and public address (Pro).
- Command bar: "battery", "ping host", "dns host", "check host:443", Speed Test, router and public address, and Wi-Fi on or off.

## 1.5.0

### Added
- Developer tools in the command bar (Business): see and stop what is listening on a port, open Git projects, connect to SSH hosts, boot iOS simulators and start Android emulators.
- Developer answers: number bases ("0xff", "255 to hex"), Unix timestamps, colours ("#FF8800", "rgb(…)") and HTTP status codes ("http 404").
- Text tools: camelCase, snake_case, kebab-case, CONSTANT_CASE and Decode JWT.

### Changed
- Finder is no longer offered under Quit.

## 1.4.0

### Added
- Command bar: unit conversions ("10 km to mi"), timers ("timer 10m tea"), world clock ("time tokyo") and dictionary look-up ("define word").
- Text tools for the copied text: case, trimming, sorting, Base64, URL encoding, JSON formatting, SHA-256 and word count; plus UUID, password, lorem ipsum and timestamp generators.
- Quit an app or all apps, mute, hidden files, eject disks, screenshots, Keep Awake, copy the IP address and a colour picker.
- Window quarters.
- The command bar ranks the items you run most often higher.

## 1.3.0

### Added
- Command bar (Option-Space): opens apps and files, calculates, runs system commands and MacSweep tools, and opens quicklinks.
- Clipboard history (Control-Option-V), with pinning. Text marked as a password by password managers is never kept.
- Snippets, pasted from the command bar or expanded from a keyword as you type.
- Window management: halves, thirds, maximize and center, from the command bar or Control-Option shortcuts.
- Floating notes (Control-Option-N), emoji search, AI chat with your own Anthropic API key, and script commands from a folder.
- A Command Bar page to manage snippets, quicklinks, the AI key and scripts.
- A 7-day free trial with every feature unlocked.

### Changed
- Plans: Pro adds clipboard history, snippets, file search, window management and notes; Business adds AI chat and script commands.

## 1.2.4

### Added
- MacSweep Dock: the gear turns when the pointer reaches the settings button and turns back when it leaves.

## 1.2.3

### Changed
- MacSweep Dock motion: the rings grow with the tab as it opens, closing eases back into the edge, the hook drips out of the tab after it opens, and the settings button and grip flow out of the hook like liquid.

## 1.2.2

### Changed
- Plans: the license key field is hidden while a license is active. Removing the license brings it back.

## 1.2.1

### Fixed
- MacSweep Dock: the tab no longer slides in from the side when it opens; it grows out of the screen edge and uncovers its rings in place.
- The statistics panel now glides between rings, with its pointer following, instead of jumping.

## 1.2.0

### Added
- Lifetime licenses: `macsweep-license issue --period lifetime` creates a key that never expires. It is not listed on the Plans screen.

### Changed
- MacSweep Dock outline: rounder shoulders, a tighter flare into the screen edge and a curved pointer on the statistics panel. The settings button and grip now sit under the tab and appear when the pointer nears its lower end.

## 1.1.0

### Added
- MacSweep Dock: a thin bar on the screen edge that opens on hover into live processor, memory and storage rings, with a statistics panel for the ring under the pointer, a one-click Smart Scan, a settings button and a grip for dragging it along or across the screen. It can also sit at the notch or above the system Dock.
- Plans: Free, Pro and Business, with a monthly cleaning allowance on Free and signed license keys.
- `macsweep-license` tool for creating the signing key and issuing license keys.
- `sweep license` and `sweep plans` commands.
- Background running is now an explicit choice, in onboarding and in Settings.

### Changed
- Source reorganised into domain, data and presentation layers (see ARCHITECTURE.md).
- Every removal goes through one service that checks the plan and the safety rules.
- Removing from the command line now needs the Business plan; scanning stays free.

### Fixed
- Protected folders are recognised regardless of letter case.
- A mounted volume can no longer be selected for removal as a whole.
- Hard links are no longer reported as duplicates.
- MacSweep no longer lists itself in the Uninstaller.

## 1.0.0

First release: Smart Scan, System Junk, Large & Old Files, Duplicates, Developer Cleanup, Space Lens, Uninstaller, Leftovers, Startup Items, Activity, Maintenance, Privacy, Shredder, menu bar item, live widget and the `sweep` command.
