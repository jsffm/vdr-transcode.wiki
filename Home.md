Welcome to the vdr-transcode wiki!

# swiss knife for transcoding

VDR Aufnahme mit ffmpeg in h264 oder hevc umwandeln. Der Script ist dafür gedacht, einzelne oder mehrere Aufnahmen so nach h264 zu wandeln, dass sie kompatibel zum vdr bleiben. Platzersparnis: bei Aufzeichnungen von ÖRs mit großen Bitraten Faktor 3 und mehr (mpeg2 -> h264). 

Export und Import möglich. 

Bearbeitung von Video-Dateien ist ebenfalls möglich.

Aufgerufen wird der Script auf der cli im Aufnahmeverzeichnis der jeweiligen Aufnahme, genauer gesagt im .rec Verzeichnis. Sollen eine größere Menge von Aufnahmen gewandelt werden siehe Automation.

Modularer Aufbau


4 Eingabe-Module vdr, Video-Datei (z.B. mkv mp4 avi), dvd, AVCHD

1 zentrales Verarbeitung Modul

2 Ausgabe-Module vdr, Video-Datei mkv mp4


Folgende Parameter sind implementiert: **must be updated**

<pre>
gentoo vdr-2.4.5 # vt -h
vt parameter
 -h [-v|-a] # this
Input
 -i &lt;file>|vdr|dvd[:&lt;track>]|&lt;http> # default vdr
 -dvd &lt;path>
 -BD &lt;path>    # AVCHD
 -tr &lt;track>   # DVD or AVCHD track
 -va &lt;seconds> # add video at end, only ts
 -ia &lt;file>|&lt;http> # second audio source
 -ic <file>          # copy chapters from an other file
Output
 -o vdr|mp4|mkv|ts|mp3 # default vdr
 -t &lt;n>       # length in seconds
 -ss &lt;position>
 -to &lt;position>
 --streams
 --inf
 --stat       # status
 --p          # streams preview
 --diag
Video
 -vc|-vcodec &lt;codec> # Video Codec copy|h264|hevc|vp8|vp9|mpeg2
 -r &lt;n>           # fps, only when needed
 -vf &lt;filter>     # video filter
 -maxr &lt;fps>      # max bitrate
 -crop &lt;w:h>
 --LB             # -vf crop=iw:ih/4*3 -aspect 16:9
 -zoom &lt;factor>   # crop=iw/&lt;factor>:ih/&lt;factor>
 -scale &lt;w:h>|hd720|hd1080|qhd
 -aspect &lt;aspect> # 16:9|4:3
 --nohw           # no hardwaredecoding
 -vb &lt;n>          # constant bitrate for h264_omx
Audio
 -ac|-acodec [&lt;str>=]&lt;codec>   # Audio Codec copy|eac3|aac|aac_he|aac_he_v2|opus
 -sel [&lt;file>:]&lt;n[-n][,n]>     # audio, subtitle stream select
 --selb           # select best audio track
 -vol &lt;factor>|&lt;stream>=&lt;factor> # Volume
 -ab &lt;n>          # constant bitrate for mp3, aac_stereo
 -lang &lt;str>=&lt;lang>[,&lt;str>=&lt;lang>]
 -stro &lt;str>=&lt;ostr>[,&lt;str>=&lt;ostr>] # Streamorder
       Sample: -stro 1=2,2=1 this should be a seperate step
 -disp <str>=default|0[,...]       # -disposition <param>
 -ch 2                             # 5.1 -> stereo
 -skip <n> # default 10, inf() and analyze(): skip first <n> seconds
Automation
 --as &             # server start, search pathes in /etc/vdr-transcode-s.conf
 --ak               # server stop
 --conf &lt;parameter> # mark for processing
 --confr            # mark recursiv gt min_br
 -min_br &lt;min_br>
 -confr &lt;min_br>    # mark recursiv gt min_br
 -confsz &lt;min_size>[M|G] # find recursiv gt min_size for marking
 --alog             # process log
 --aq               # process queue
 --ac               # check processed
 --rmdel            # deletes processed records, marked to delete, use on your own risk
 --astat            # show status like out_stat
Configuration /etc/vdr-transcode.conf
 video configuration
 -h264 copy|h264|hevc|vp8|vp9|mpeg2
 -h264_HD &lt;codec> # HD only
 -hevc copy|h264|hevc|vp8|vp9|mpeg2
 -mpeg2 copy|h264|hevc|vp8|vp9|mpeg2
 -mpeg4 copy|h264|hevc|vp8|vp9|mpeg2
 -vc1 copy|h264|hevc|vp8|vp9|mpeg2
 -vp8 copy|h264|hevc|vp8|vp9|mpeg2
 -vp9 copy|h264|hevc|vp8|vp9|mpeg2
 -g &lt;n>           # goplength default 50
 -h264_q|-crf &lt;n> # quality h264 default 21, &lt; better &gt; smaller
                    for h264_nvenc default 32
 -quality &lt;n>     # vaapi h264 quality
 -hevc_q|-cq &lt;n>  # quality hevc default 28, &lt; better &gt; smaller
                    for hevc_nvenc default 36
 -vp9_q|-gq &lt;n>   # quality vp8/9 default 30, &lt; better &gt; smaller
                    for vp9_vaapi try 120
 -h264enc libx264|h264_nvenc|h264_vaapi|h264_omx
 -h264_level &lt;level> # default 4.1
 -h264_br         # bitrate for h264_omx, -b works too
 -hevcenc hevc_nvenc|hevc_vaapi|libx265|libkvazaar
 -hevc_level &lt;level>
 -hevc_profile &lt;profile>     # main|main10
 -nvenc_preset &lt;preset>      # if you know, what you are doing
 -pix_fmt &lt;pix_fmt>          # e.g. yuv420p
 -hwaccel cuvid|vaapi|vdpau|-
 -libva i965|iHD
 audio configuration
 -ac3 copy|eac3|aac|aac_he|aac_he_v2|opus
 -ac3_stereo aac|aac_he|eac3|-
 -eac3 copy|aac|aac_he|aac_he_v2|opus
 -dts copy|ac3|eac3|aac|opus
 -mp2 copy|aac|aac_he|aac_he_v2|opus
 -mp3 copy|aac
 -aac_stereo_br|-aac_br &lt;br> # default 96k
 -aac_6ch_br &lt;br>    # default 256k
 -aac_vbr &lt;1-5>      # experimental
 -opus_br &lt;kbit>     # 2ch br in kbit default 64
 -chan_sel &lt;chan_id>=&lt;str>[,&lt;str>]
 -aaclib aac|libfdk_aac|libfaac # default aac
 other 
 -o vdr|mp4|mkv|ts|mp3 # default vdr
 --out_stat            # alternate output on screen
 -out_stat log|stat    # alternate output on screen
 -dvdvideo 1           # -f dvdvideo
 -vdr &lt;path_to_vdr>
 -ffmpeg &lt;path_to_ffmpeg>
 -ffprobe &lt;path_to_ffprobe>
 -mark &lt;mark>     # mark at the end of transcoded recordings
 -odir &lt;path>     # output directory
 -probesize &lt;n>   # probesize
 No longer needed:
 -server_pid &lt;pid_file>      # default /var/run/vt_server.pid
                             # for run as user use e.g. ~/vt_server.pid
                             # deprecated, use -pid_dir
 -pid_dir &lt;pid_path>         # default /var/run
                             # for run as user use e.g. ~
 -server_log &lt;log_file>      # default /var/log/vdr-transcode.log
                             # for run as user use e.g. ~/vdr-transcode.log
</pre>
Das sieht erst mal kompliziert aus, ist aber ganz einfach (Eingabe für vdr-Aufnahmen im Aufnahmeverzeichnis):

Eine vdr-Aufzeichnung nach mp4 exportieren: (Standard-Eingabe ist vdr)

<code>vt -o mp4</code>

Ein mp4 oder mkv nach vdr konvertieren: (Standard-Ausgabe ist vdr)

<code>vt -i &lt;datei&gt;</code>

Aufzeichnung in mpeg2 nach h264 konvertieren um Platz zu sparen (mpeg2 -> h264 ist Standard)

<code>vt</code> kein Parameter notwendig.

Aufzeichnung nach hevc konvertieren um Platz zu sparen, derzeit nur mit NVIDIA-Karte mit encoder oder vaapi sinnvoll, per CPU sehr zeitaufwändig. Sinnvoll bei HD.

<code>vt -h264 hevc</code> oder <code>vt -vc hevc</code>

### Preview

<code>--p</code>

<pre>
vdr3-2 2024-05-06.20.00.21-0.rec # vt --p -sel 4
Size: 1.9G
Duration: 00:16:45.02, start: 62263.117500, bitrate: 15900 kb/s
Stream #0:0[0x65]: Video: h264 (Main) ([27][0][0][0] / 0x001B), yuv420p(tv, bt709, progressive), 1280x720 [SAR 1:1 DAR 16:9], 50 fps, 50 tbr, 90k tbn
Stream #0:1[0x66](deu): Audio: mp2 ([3][0][0][0] / 0x0003), 48000 Hz, stereo, fltp, 192 kb/s
Stream #0:2[0x67](mis): Audio: mp2 ([3][0][0][0] / 0x0003), 48000 Hz, stereo, fltp, 128 kb/s
Stream #0:3[0x68](qks): Audio: mp2 ([3][0][0][0] / 0x0003), 48000 Hz, stereo, fltp, 192 kb/s
Stream #0:4[0x69](deu): Audio: ac3 (AC-3 / 0x332D4341), 48000 Hz, stereo, fltp, 448 kb/s
Stream #0:5[0x6a](deu): Subtitle: dvb_subtitle ([6][0][0][0] / 0x0006) (hearing impaired)
hwaccel=cuvid
0: h264 -> 0: hevc hevc_nvenc
4: deu ac3 -> 1: aac
==> ../2024-05-06.20.00.21-1.rec</pre>

### Alternative Ausgabe

Eintrag in die Konfiguration.

<code>--out_stat</code> oder <code>-out_stat stat</code>
Start mit Status-Anzeige statt Protokoll

<code>-out_stat log</code>
Start mit Protokoll

es kann jederzeit mit zwischen Status und Protokoll umgeschaltet werden.

<pre>
../2024-05-06.20.00.21-1.rec/logfile
Duration: 00:16:45, fps=50 WDR HD Köln (S)
fps=464 time=00:09:01 53% 9.29x
Size: 1.9G -> 152.5M 7%
Est: 00:00:50

Avail
  65G

s=stat, l=log, q=quiet, h=halt, p=suspend, r=resume</pre>

In Entwicklung:

Ausgabe über dialog

![dialog](https://private-user-images.githubusercontent.com/11216618/333836965-bcf78300-2d12-4bf0-a470-25b689c97ac4.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTY4NDk2MDMsIm5iZiI6MTcxNjg0OTMwMywicGF0aCI6Ii8xMTIxNjYxOC8zMzM4MzY5NjUtYmNmNzgzMDAtMmQxMi00YmYwLWE0NzAtMjViNjg5Yzk3YWM0LmdpZj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA1MjclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNTI3VDIyMzUwM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPThjZWVjZGQxOTIxYzU2N2NlMzZiNjk4MTgwMDE5N2ZlZjkyZWQwOTRjNzY5NmE3YTA3ZWU4NjYwOWMwM2VjZDkmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.SojMP-gXt9ESGtHd_6GsmlVdaZwtFUUUEqf3UxfG2Yo)

### Channel select

<code>-chan_sel &lt;chan_id>=&lt;str>[,&lt;str>]</code>

Select Audiostream für bestimmte Sender

z.B.

<pre>
-chan_sel S19.2E-1-1007-4914=1,3 # ServusTV HD Deutschland
-chan_sel S19.2E-1-1021-28332=4 # WDR HD Köln
</pre>

Standard Vorgaben können in einer Datei <code>/etc/vdr-transcode.conf</code> eingetragen werden.

## Installation:

vdr-transcode.gz herunterladen und in <code>/usr/local/bin</code> speichern.

Wenn notwendig, Endung .gz, entpacken mit gzip -d

vdr-transcode.conf.gz herunterladen, in /etc speichern und entpacken.

Für die verkürzte Eingabe muss ein symb. link angelegt werden:

<code>ln -s vdr-transcode vt</code>

Debiannutzer finden [hier](https://www.deb-multimedia.org/) eine passende ffmpeg-Version, die auch libfdk_aac enthält

## Automation:

Aufzeichnungen werden durch eine Datei vt.conf gekennzeichnet, dort können Parameter zur Bearbeitung enthalten sein. Parameter können mit vt --conf <parameter> angelegt werden.

Der Prozess wird mit <code>vt --as &</code> gestartet und kann mit <code>vt --ak</code> beendet werden.

<code>vt --astat</code> Permanente Anzeige wie bei <code>--out_stat</code>

Suchpfade werden in <code>/etc/vdr-transcode-s.conf</code> angelegt.

Aufzeichnungen markieren über Menü:

reccmds.conf

<pre>
vdr-transcode {
    touch : x() { /usr/bin/touch $1/vt.conf; }; x
    hevc : x() { /bin/echo -vc hevc > $1/vt.conf; }; x
    inf : x() { /usr/local/bin/vt -i $1 --inf; }; x
    }</pre>
## Links

https://www.vdr-portal.de/forum/index.php?thread/133225-vdr-transcode-swiss-knife-for-transcoding/
