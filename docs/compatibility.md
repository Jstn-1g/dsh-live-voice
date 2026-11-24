# Compatibility receipt

This receipt records only environments and paths backed by reproducible evidence.
An unlisted combination is unverified, not implicitly compatible.

## Verified combinations

| DSH | Voice | System | Toolchain | Check | Result | Limits |
| --- | --- | --- | --- | --- | --- | --- |
| `dsh-v0.1.1-rc.2` (`b150a551b8d465e31e418e1b2eaf5e79bbb7d28e`) official shipped Web profile | Merge `584e7bb1daa6f5f74b621b809aafd79b759f5191` | Windows `10.0.26200` / Not recorded | Not recorded | [Sanitized receipt](https://github.com/Jstn-1g/dsh-live-voice/issues/7#issuecomment-5461139958) from evidence commit `708e83e7a83a22839ee1d35be3f6bc1b6a27b5d4`; Chrome `151.0.7922.170`, Playwright `1.61.1`; official-profile idle and active BFCache lifecycle with synthetic audio and a fake loopback provider | Passed; receipt published 2026-08-29 | This does not verify independent reproduction, credential-backed Qwen or another live provider, physical microphone or speaker, OS device indicators, or packaged Desktop behavior. |
| `dsh-v0.1.2-alpha.1` (`cd5ef8148158c3a752a658978873241fdf8e2bbc`) clean source-built Web UI | Release `10bd8bf504cf17fb24523f2c18e9f8a586a41167` | Windows `10.0.26200` / Not recorded | Node `24.19.0` / Not recorded | [v0.3.0-preview.3 release receipt](https://github.com/Jstn-1g/dsh-live-voice/releases/tag/v0.3.0-preview.3); Chrome `151`, Playwright `1.61.1`; official Web UI authenticated session, BFCache restore, stream reconnection, SPA session switch, socket/provider teardown, fresh consent with synthetic Web Audio and loopback provider; artifact SHA-256 `016ce06f37e635413734cdb2aa814d1714651b92ff8ac92306bd56dfd64af33d` | Passed; release published 2026-08-29 | Credential-backed Qwen, live provider, physical microphone/speaker, OS device indicators, and packaged Desktop behavior remain unverified. |

This table is explicitly non-exhaustive; only combinations backed by
reproducible evidence are recorded.

## Adding a receipt

Add a row only when the exact DSH and plugin release or commit, operating system,
architecture, Node and pnpm versions, procedure, result/date, and limitations are
recorded in a public tester report or release-gate comment. Link that evidence in
the verification column. Keep credentials, audio, transcripts, workspace content,
personal data, and identifying logs out of this document.
