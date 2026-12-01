# `@leafac/ffmpeg`

**🎞️ Install FFmpeg as an npm package**

## Installation

```console
$ npm install @leafac/ffmpeg
```

> **Note:** For quick-and-easy testing you may run FFmpeg from the command line with `npx` instead of installing it explicitly:
>
> ```console
> $ npx @leafac/ffmpeg
> ```

> **Note:** By default the latest version of FFmpeg is installed. You may specify a version in `package.json` with a `ffmpeg` property, for example:
>
> `package.json`
>
> ```json
> {
>   "ffmpeg": "9.1.7"
> }
> ```

## Usage

```console
$ npx ffmpeg
```

> **Note:** If the command above doesn’t work, which may happen in particular on Windows, use the path to the binary instead of `npx`:
>
> ```console
> > .\node_modules\.bin\ffmpeg.exe
> ```

## Related Work

**[`ffmpeg-static`](https://www.npmjs.com/package/ffmpeg-static)**

It’s very similar to `@leafac/ffmpeg`, but only supports older versions of FFmpeg.

## Sources

- https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/autobuild-2026-11-30-12-45
  - https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/download/autobuild-2026-11-30-12-45/ffmpeg-n9.1-7-gb19b76de55-win64-gpl-9.1.zip
  - https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/download/autobuild-2026-11-30-12-45/ffmpeg-n9.1-7-gb19b76de55-winarm64-gpl-9.1.zip
  - https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/download/autobuild-2026-11-30-12-45/ffmpeg-n9.1-7-gb19b76de55-linux64-gpl-9.1.tar.xz
  - https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/download/autobuild-2026-11-30-12-45/ffmpeg-n9.1-7-gb19b76de55-linuxarm64-gpl-9.1.tar.xz
- https://evermeet.cx/ffmpeg/
  - https://evermeet.cx/ffmpeg/ffmpeg-9.1.7z
- https://osxexperts.net/
  - https://www.osxexperts.net/ffmpeg91arm.zip
