**Create DASH Manifest (MPD) and Segments Using FFmpeg**



**For VideoA** 



ffmpeg -y -i vA\_1500.mp4 -i vA\_2000.mp4 -i vA\_4000.mp4 -map 0:v -map 1:v -map 2:v -c:v copy -f dash -seg\_duration 4 -use\_template 1 -use\_timeline 1 -init\_seg\_name "init-\\$RepresentationID\\$.mp4" -media\_seg\_name "chunk-\\$RepresentationID\\$-\\$Number%05d\\$.m4s" manifest\_videoA.mpd



**For VideoB** 



ffmpeg -y -i vB\_1500.mp4 -i vB\_2000.mp4 -i vB\_4000.mp4 -map 0:v -map 1:v -map 2:v -c:v copy -f dash -seg\_duration 4 -use\_template 1 -use\_timeline 1 -init\_seg\_name "init-\\$RepresentationID\\$.mp4" -media\_seg\_name "chunk-\\$RepresentationID\\$-\\$Number%05d\\$.m4s" manifest\_videoB.mpd

