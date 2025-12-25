# ffmpeg-tc-research
Study of FFmpeg and Linux Traffic Control (tc) commands

ffmpeg:
  description: "FFmpeg commands for video analysis, processing, and streaming"

  commands:
    - id: 1
      name: "Video information"
      command: "ffprobe input.mp4"
      purpose: "Displays video duration, codec, bitrate, resolution, and frame rate"

  id: 2
      name: "Convert video format"
      command: "ffmpeg -i input.mp4 output.mkv"
      purpose: "Converts video from MP4 to MKV format"

   id: 3
      name: "Extract audio"
      command: "ffmpeg -i input.mp4 audio.mp3"
      purpose: "Extracts audio stream from a video file"

  id: 4
      name: "Change resolution"
      command: "ffmpeg -i input.mp4 -vf scale=640:360 output.mp4"
      purpose: "Resizes video to lower resolution"

   id: 5
      name: "Change frame rate"
      command: "ffmpeg -i input.mp4 -r 30 output.mp4"
      purpose: "Changes frame rate to 30 FPS"

   id: 6
      name: "Compress video"
      command: "ffmpeg -i input.mp4 -b:v 800k output.mp4"
      purpose: "Reduces video size by lowering bitrate"

   id: 7
      name: "Trim video"
      command: "ffmpeg -i input.mp4 -ss 00:00:10 -to 00:01:00 output.mp4"
      purpose: "Cuts a specific portion of the video"

  id: 8
      name: "Mute audio"
      command: "ffmpeg -i input.mp4 -an output.mp4"
      purpose: "Removes audio from video"

   id: 9
      name: "Extract frames"
      command: "ffmpeg -i input.mp4 frame_%03d.jpg"
      purpose: "Extracts video frames as images"

   id: 10
      name: "Add watermark"
      command: "ffmpeg -i input.mp4 -i logo.png -filter_complex overlay=10:10 output.mp4"
      purpose: "Adds watermark logo to video"

  id: 11
      name: "Convert to GIF"
      command: "ffmpeg -i input.mp4 output.gif"
      purpose: "Creates GIF from video"

   id: 12
      name: "Merge audio and video"
      command: "ffmpeg -i video.mp4 -i audio.mp3 -c copy output.mp4"
      purpose: "Merges separate audio and video files"

   id: 13
      name: "Change aspect ratio"
      command: "ffmpeg -i input.mp4 -aspect 16:9 output.mp4"
      purpose: "Forces aspect ratio"

   id: 14
      name: "Convert to H.264"
      command: "ffmpeg -i input.mp4 -c:v libx264 output.mp4"
      purpose: "Encodes video using H.264 codec"

   id: 15
      name: "Convert to HLS"
      command: "ffmpeg -i input.mp4 -hls_time 10 -hls_playlist_type vod index.m3u8"
      purpose: "Creates HLS streaming files"

   id: 16
      name: "Live stream RTMP"
      command: "ffmpeg -re -i input.mp4 -f flv rtmp://server/live"
      purpose: "Streams video to RTMP server"

  id: 17
      name: "Record webcam"
      command: "ffmpeg -f v4l2 -i /dev/video0 output.mp4"
      purpose: "Records video from webcam"

   id: 18
      name: "Record screen"
      command: "ffmpeg -f x11grab -i :0.0 output.mp4"
      purpose: "Captures screen recording"

   id: 19
      name: "Add subtitles"
      command: "ffmpeg -i input.mp4 -vf subtitles=sub.srt output.mp4"
      purpose: "Burns subtitles into video"

   id: 20
      name: "Change audio bitrate"
      command: "ffmpeg -i input.mp4 -b:a 96k output.mp4"
      purpose: "Reduces audio quality to save bandwidth"


tc:
  description: "Linux Traffic Control (tc) commands for network emulation"

  commands:
    - id: 1
      name: "Show qdisc"
      command: "tc qdisc show"
      purpose: "Displays active queue disciplines"

    -  
  id: 2
      name: "Add delay"
      command: "tc qdisc add dev eth0 root netem delay 100ms"
      purpose: "Simulates network delay"

  id: 3
      name: "Add packet loss"
      command: "tc qdisc add dev eth0 root netem loss 2%"
      purpose: "Simulates packet loss"

   id: 4
      name: "Add jitter"
      command: "tc qdisc add dev eth0 root netem delay 100ms 20ms"
      purpose: "Adds variable delay"

   id: 5
      name: "Add duplicate packets"
      command: "tc qdisc add dev eth0 root netem duplicate 1%"
      purpose: "Duplicates packets"

   id: 6
      name: "Add corruption"
      command: "tc qdisc add dev eth0 root netem corrupt 0.5%"
      purpose: "Corrupts packets"

   id: 7
      name: "Limit bandwidth"
      command: "tc qdisc add dev eth0 root tbf rate 1mbit burst 32kbit latency 400ms"
      purpose: "Limits network speed"

  id: 8
      name: "Delete qdisc"
      command: "tc qdisc del dev eth0 root"
      purpose: "Removes traffic control rules"

   id: 9
      name: "Show classes"
      command: "tc class show dev eth0"
      purpose: "Displays class hierarchy"

  id: 10
      name: "Show filters"
      command: "tc filter show dev eth0"
      purpose: "Displays active filters"

  id: 11
      name: "Add HTB root"
      command: "tc qdisc add dev eth0 root handle 1: htb default 10"
      purpose: "Creates HTB queue"

  id: 12
      name: "Add HTB class"
      command: "tc class add dev eth0 parent 1: classid 1:10 htb rate 1mbit"
      purpose: "Assigns bandwidth to class"

   id: 13
      name: "Attach netem"
      command: "tc qdisc add dev eth0 parent 1:10 netem delay 50ms"
      purpose: "Applies delay to class"

   id: 14
      name: "Add ingress"
      command: "tc qdisc add dev eth0 ingress"
      purpose: "Controls incoming traffic"

  id: 15
      name: "Policing"
      command: "tc filter add dev eth0 parent ffff: protocol ip u32 match ip src 0.0.0.0/0 police rate 1mbit burst 10k drop"
      purpose: "Limits incoming traffic rate"

   id: 16
      name: "View statistics"
      command: "tc -s qdisc show dev eth0"
      purpose: "Shows traffic statistics"

   id: 17
      name: "Change delay"
      command: "tc qdisc change dev eth0 root netem delay 200ms"
      purpose: "Modifies existing delay"

  id: 18
      name: "Add reordering"
      command: "tc qdisc add dev eth0 root netem reorder 25% 50%"
      purpose: "Simulates packet reordering"

   id: 19
      name: "Add loss + delay"
      command: "tc qdisc add dev eth0 root netem loss 1% delay 100ms"
      purpose: "Combines network issues"

  id: 20
      name: "Clear all rules"
      command: "tc qdisc del dev eth0 root || true"
      purpose: "Safely clears traffic rules"
