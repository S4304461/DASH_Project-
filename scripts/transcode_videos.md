**For VIDEOA**

**Convert to 1.5 Mbps (Low Quality)**



ffmpeg -y -i videoA.mp4 \\

-c:v libx264 \\

-b:v 1500k \\

-maxrate 1500k \\

-bufsize 3000k \\

-vf "scale=1280:-2" \\

-c:a aac -b:a 128k \\

vA\_1500.mp4



**Convert to 2.0 Mbps (Medium Quality)**



ffmpeg -y -i videoA.mp4 \\

-c:v libx264 \\

-b:v 2000k \\

-maxrate 2000k \\

-bufsize 4000k \\

-vf "scale=1280:-2" \\

-c:a aac -b:a 128k \\

vA\_2000.mp4



**Convert to 4.0 Mbps (High Quality)**



ffmpeg -y -i videoA.mp4 \\

-c:v libx264 \\

-b:v 4000k \\

-maxrate 4000k \\

-bufsize 8000k \\

-vf "scale=1920:-2" \\

-c:a aac -b:a 192k \\

vA\_4000.mp4





**For VIDEOB**

**Convert to 1.5 Mbps (Low Quality)**



ffmpeg -y -i videoB.mp4 \\

-c:v libx264 \\

-b:v 1500k \\

-maxrate 1500k \\

-bufsize 3000k \\

-vf "scale=1280:-2" \\

-c:a aac -b:a 128k \\

vB\_1500.mp4



**Convert to 2.0 Mbps (Medium Quality)**



ffmpeg -y -i videoB.mp4 \\

-c:v libx264 \\

-b:v 2000k \\

-maxrate 2000k \\

-bufsize 4000k \\

-vf "scale=1280:-2" \\

-c:a aac -b:a 128k \\

vB\_2000.mp4



**Convert to 4.0 Mbps (High Quality)**



ffmpeg -y -i videoB.mp4 \\

-c:v libx264 \\

-b:v 4000k \\

-maxrate 4000k \\

-bufsize 8000k \\

-vf "scale=1920:-2" \\

-c:a aac -b:a 192k \\

vB\_4000.mp4

