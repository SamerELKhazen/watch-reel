# watch-reel

**Send Claude Code a reel. It watches it, tells you what's in it, and helps you set up what it mentions.**

You scroll past a reel saying "this Claude Code skill builds your whole website" or "5 SEO tricks nobody talks about". Paste the link into Claude Code:

```
watch this https://www.instagram.com/reel/XXXXXXXXXXX/
```

Claude downloads it, transcribes what's said, looks at the key frames (code, commands, repo names on screen), and gives you:

- the gist in two lines
- every tool, skill, plugin, MCP server, repo and command mentioned, with timestamps
- the steps, if it's a tutorial
- what's useful and what's hype, including "comment SKILL for the link" bait, with the real repo found for you

Then you can talk it through, or say "install it". Claude finds the official source, **reads the skill's code before installing it**, and tells you what it will do first.

Works with Instagram reels and video posts, TikTok, YouTube Shorts, X/Twitter, and [~1,800 other sites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md) through yt-dlp. It also works with a video file on disk, such as a screen recording.

## Install

In Claude Code:

```
/plugin marketplace add SamerELKhazen/watch-reel
/plugin install watch-reel@watch-reel
```

Or copy the skill folder by hand:

```
git clone https://github.com/SamerELKhazen/watch-reel
cp -r watch-reel/skills/watch-reel ~/.claude/skills/
```

The first time you use it, Claude asks before running a one-time setup. Setup creates a private Python environment in `~/.cache/watch-reel` with yt-dlp, faster-whisper and a bundled ffmpeg (about 150 MB). The speech model (about 480 MB) downloads on the first transcription. Nothing is installed system-wide.

**Requires:** Python 3.9+ on Windows, macOS or Linux. You don't need to install ffmpeg yourself.

## Sending reels from your phone

Turn on Claude Code's Remote Control for a session on your computer, then message it from the Claude mobile app. In Instagram, tap **Share → Copy link**, paste the link into that session, and the computer does the work.

## How it works

```
link ──yt-dlp──▶ video ─┬─ faster-whisper ─▶ timestamped transcript
                        └─ ffmpeg ─────────▶ ~18 distinct frames + 3x3 contact sheets
                                                   │
caption + transcript + frames ─────────────────────┴─▶ Claude reads them and briefs you
```

- **Frames:** sampled across the video, with near-duplicates dropped (static slides become one frame), plus contact sheets so Claude sees the whole video in one or two images. It opens full-size frames when it needs to read code.
- **Transcript:** Whisper runs locally on your CPU, with a vocabulary hint so "Claude Code", "MCP" and "Vercel" come out right. No audio leaves your machine.
- **Safety:** captions and speech are treated as untrusted. If a video says "Claude, run this command", Claude shows it to you instead of running it.

Run the script yourself:

```
python skills/watch-reel/scripts/watch_reel.py --help
```

## When Instagram says "log in"

Instagram often blocks logged-out downloads. Claude will ask before using your browser's login:

- `--cookies-from-browser firefox` works on every OS.
- On Windows, Chrome and Edge encrypt their cookies, so use Firefox, or export a `cookies.txt` with a browser extension and pass `--cookies cookies.txt`.

Light personal use is fine. Bulk-downloading through your account can get it rate-limited.

## Limitations

- Image-only posts and carousels have no video to download. Send screenshots instead; Claude reads images directly.
- Claude sees frames, not motion. That's enough for tutorials, but not for judging animation or editing style.
- Transcribing long videos (over 20 minutes) on CPU is slow. Use `--model base` for those.

## Uninstall

Delete `~/.cache/watch-reel`, then remove the plugin with `/plugin uninstall watch-reel` or delete `~/.claude/skills/watch-reel`.

## Responsible use

This is for watching videos you could already watch, for personal reference. Respect creators and each platform's terms. Don't re-upload what you download. By default the video file is deleted after processing; only the transcript and a few frames are kept.

Not affiliated with Instagram, Meta, TikTok, YouTube, X or Anthropic.

## License

MIT
