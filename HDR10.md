---

### What is HDR10+?

**HDR10+** is an open-standard, dynamic HDR format developed primarily by Samsung, with partners like Panasonic and 20th Century Fox (now part of Disney). As the name implies, it takes the baseline HDR10 standard and adds a "+" feature to it.

### HDR10 vs. HDR10+: The Core Difference

| Feature | **HDR10** | **HDR10+** |
| :--- | :--- | :--- |
| **Metadata Type** | **Static** Metadata | **Dynamic** Metadata |
| **Application** | Information is sent **once** for the **entire** video. | Information is sent continuously, **scene-by-scene** or even frame-by-frame. |

Let's use an analogy to make this clear.

*   **HDR10 (Static):** Imagine you're telling your TV how to display a two-hour movie. You tell it **only once** at the beginning: "For this entire film, the brightest possible scene is 1000 nits and the darkest is 0.005 nits. Use this single range to display everything."
    *   **The Problem:** A very dark cave scene and a very bright beach scene are both processed using the same overall brightness limits. This can cause details in the darks to be crushed or details in the highlights to be clipped.

*   **HDR10+ (Dynamic):** As you watch the movie, your TV receives new instructions **every time the scene changes.**
    *   For the dark cave scene: "This scene's maximum brightness is only 50 nits. Preserve all the detail in the shadows."
    *   For the bright beach scene: "This scene goes up to 1000 nits. Make the sunlight look brilliant and intense."
    *   By providing scene-specific tone mapping guidance, HDR10+ helps the TV render an optimal picture at every moment.

### How Does HDR10+ Use SEI Messages?

HDR10+ employs a clever method that ensures **backward compatibility** with HDR10.

1.  **Base Layer is HDR10:** An HDR10+ video stream is fundamentally an HDR10 stream. It contains the standard static metadata:
    *   **SEI `payloadType` 137** (Mastering Display Color Volume)
    *   **SEI `payloadType` 144** (Content Light Level Information)

2.  **Enhancement Layer for Dynamic Data:** On top of this base layer, it adds the dynamic metadata in a **separate SEI message**. This information is carried inside a "user-registered" SEI message using **SEI `payloadType` 239**, as defined by the technical standard ST 2094-40.

### How It Works in Practice

*   **An HDR10+ Certified TV:** When playing the stream, the TV reads the standard SEI 137 and 144 messages, but it also looks for and reads the **SEI 239 message**. It uses this dynamic data to perform scene-by-scene tone mapping for a superior picture.
*   **A Standard HDR10 TV:** This TV doesn't understand the SEI 239 message, so it **simply ignores it.** Instead, it reads only the base SEI 137 and 144 messages and plays the content as a standard HDR10 video.

This architecture is highly efficient, as content creators can produce a single file that delivers the best possible experience on HDR10+ displays while remaining fully compatible with the vast number of HDR10-only displays.

---

### Final Comparison Summary

| Feature | **HDR10** | **HDR10+** |
| :--- | :--- | :--- |
| **Metadata** | Static | Dynamic |
| **Picture Optimization** | Single setting for the entire video | Scene-by-scene optimization (better contrast & detail) |
| **Key SEI Messages** | **137** (Mastering Display)<br>**144** (Content Light Level) | **137**, **144** (Base) + **239** (Dynamic Info) |
| **Licensing** | Completely free | Royalty-free (but has a small annual admin fee for certification) |
| **Competing Tech** | (The baseline standard) | **Dolby Vision** |

In conclusion, **HDR10+ is a high-quality HDR standard designed to overcome the limitations of HDR10 by adding scene-by-scene optimization, putting it in direct competition with Dolby Vision.**



> <img src="https://github.com/user-attachments/assets/32c1047f-3659-4c44-878b-e2267de0439e" alt="test" width="70%">


2. Tool
> `export HDR10PLUS_JSON=/home/bailout/hevc/hdr10plus_metadata.json`

> `export X265_PARAMS="hdr-opt=1:repeat-headers=1:colorprim=bt2020:transfer=smpte2084:colormatrix=bt2020nc:master-display=G(13250,34500)B(7500,3000)R(34000,16000)WP(15635,16450)L(10000000,50):max-cll=1000,300:dhdr10-info=$HDR10PLUS_JSON"`

> `ffmpeg -i hevc_4K60P_bilibili_pq_1.mp4 -vf "scale=180:-2" -c:v libx265 -x265-params "$X265_PARAMS" -tag:v hvc1 output_missile_b.mp4`

