With help of encoding functionality of mpv, bomi provides simple interface to create video clip since 0.9.7.
You can find related menu in 'Video > Make Video Clip'.

# Container format

Container format is determined automatically by extension name.
For now, bomi provides next choices for extension: mkv, mp4, webm, gif.

For each container, next combination of codes is recommended.

* mkv: video codec: libx264, audio codec: libvorbis
* mp4: video codec: libx264, audio codec: aac
* webm: video codec: libvpx, audio codec: libvorbis
* gif: video codec: gif (exclusively), audio codec: disabled

Note that it's known that the encoding quality by built-in aac encoder in FFmpeg is not good.
However, it's the sole option which is available for GPLed application including bomi.
You'd better use mkv or webm for container format unless you have to use mp4.

# Codec options

There are tons of codecs for video/audio but usually, you would use a few codecs which are recommend in above.
You can specify encoding options for each codec in next form:

`opt1=val1,opt2=val2,opt3=val3 ...`

These options correspond to mpv's --ovcopts for video codecs and --acopts for audio codecs, which are turned out to correspond FFmpeg options, too.
If you don't specify any options, default option of FFmpeg will be used.

Most important options are in next list.

* `b`: set constant bitrate(CBR). (ex. b=128k)
* `q`: quality for variable bitrate(VBR) (ex. q=3). Same as `qscale`.

These values may be interpreted differently depending on codec.
For full comprehensive description, you'd better read FFmpeg documentation.

## Recomended option for major codecs

* libx264 (https://trac.ffmpeg.org/wiki/Encode/H.264)

The default option would be create acceptable result.
Default option corresponds: `crf=23,preset=medium,profile=baseline`.

* libvpx (https://trac.ffmpeg.org/wiki/Encode/VP8)

It's highily recommended to set `b` or `crf` option.
If you remove all options, the result would be quite bad.
`b=1M` or `crf=10` is recommended.

* libvorbis (https://trac.ffmpeg.org/wiki/TheoraVorbisEncodingGuide)

Never use `b` option for libvorbis. libvorbis is specialized for VBR.
Available range for `qscale` option is 0-10, where 10 is highest quality.
Default option which corresponds `q=3` would be fine.

* libmp3lame (https://trac.ffmpeg.org/wiki/Encode/MP3)

Use `b` for CBR or `q` for VBR.
Default option corresponds `q=4` would be close to perceptual transparency.