**# DASH Project**



**## Overview**

This project demonstrates \*\*Adaptive Video Streaming\*\* using \*\*Dynamic Adaptive Streaming over HTTP (DASH)\*\* technology, \*\*FFMPEG\*\*, and virtualized network experiments. The experiment evaluates the streaming system under three network scenarios: 



1\. Normal network conditions  

2\. Bandwidth-limited conditions  

3\. Packet loss/congestion conditions  



A \*\*Mean Opinion Score (MOS)\*\* evaluation is included to quantify the \*\*Quality of Experience (QoE)\*\* from a user perspective.



**## Installation / Deployment**



1\. \*\*Install FFMPEG\*\* on your system (Linux/Windows/macOS).  

2\. Copy the source videos into the `videos/` folder.  

3\. Run FFMPEG commands to generate DASH segments at multiple bitrates.  

4\. Host the `streams/` folder on a web server:

&nbsp;  - Apache: `/var/www/html/dash/`

&nbsp;  - Python HTTP server: `python3 -m http.server 8000`  

5\. Open the DASH player in a browser:



6\. Test playback under different network scenarios and observe adaptive bitrate changes.




**## Notes**



\- Ensure the \*\*browser and server are on the same network\*\* for proper DASH playback.  

\- Use the \*\*Network tab in developer tools\*\* to observe segment downloads and adaptive bitrate behavior.  

\- This README should guide users to replicate the experiment without additional setup.





