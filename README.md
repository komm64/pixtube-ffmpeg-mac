# pixtube-ffmpeg-mac

LGPL-only FFmpeg for macOS arm64, built by GitHub Actions from the official
release tarball. `ffmpeg` and `ffprobe` are statically linked separate programs, so an
app can sign them with the hardened runtime and they can be replaced with any compatible build.

- No `--enable-gpl`, `--enable-nonfree` or `--enable-version3`: LGPL 2.1 or later.
- H.264: the macOS VideoToolbox encoder (`h264_videotoolbox`). No H.264 encoder is built in.
- ProRes: FFmpeg's own `prores_ks`.
- VP8/VP9 decoding with alpha: libvpx (BSD), linked statically.
- Sources are pinned by SHA-256 in the workflow and kept as a build artifact.

The artifact holds `ffmpeg/` (`ffmpeg`, `ffprobe`) and `licenses/`
(FFmpeg-NOTICE.txt with the exact configure line, the LGPL text, libvpx LICENSE and PATENTS).
