1. Background
* HDR10+ is an advanced High Dynamic Range (HDR) video technology that enhances the visual experience by adding "dynamic metadata" to the base HDR10 format. 
* High Dynamic Range (HDR) refers to display technology that offers a wider range of brightness, deeper blacks, and a greater color palette compared to traditional Standard Dynamic Range (SDR).

<img src="[images/screenshot.jpg](ttps://github.com/user-attachments/assets/32c1047f-3659-4c44-878b-e2267de0439e)" alt="test" width="50%">

![image](https://github.com/user-attachments/assets/32c1047f-3659-4c44-878b-e2267de0439e)


2. Tool
> `export HDR10PLUS_JSON=/home/bailout/hevc/hdr10plus_metadata.json`

> `export X265_PARAMS="hdr-opt=1:repeat-headers=1:colorprim=bt2020:transfer=smpte2084:colormatrix=bt2020nc:master-display=G(13250,34500)B(7500,3000)R(34000,16000)WP(15635,16450)L(10000000,50):max-cll=1000,300:dhdr10-info=$HDR10PLUS_JSON"`

> `ffmpeg -i hevc_4K60P_bilibili_pq_1.mp4 -vf "scale=180:-2" -c:v libx265 -x265-params "$X265_PARAMS" -tag:v hvc1 output_missile_b.mp4`

