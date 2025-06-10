---

### HEVC SEI Messages: The Technical Foundation

In the HEVC standard, all data is organized into packets called **NAL (Network Abstraction Layer) units**. There are different types of NAL units for different kinds of data:

*   **VCL (Video Coding Layer) NAL units:** Contain the actual picture data (the coded slices of I, P, and B frames). This is the bulk of the video stream.
*   **Non-VCL NAL units:** Contain metadata and parameters required to decode the video. This includes:
    *   **VPS, SPS, PPS:** Parameter sets that define codec profile, resolution, framerate, etc.
    *   **SEI Messages:** The focus of our discussion.

An HEVC SEI message is a specific type of non-VCL NAL unit. The HEVC specification defines a long list of standardized SEI messages, each identified by a unique number called a `payloadType`.

### The Most Important SEI Messages in HEVC

While the standard defines dozens of SEI message types, a few are critical for modern video workflows, especially for HDR and streaming.

#### 1. Mastering Display Color Volume (payloadType 137)

This is the cornerstone of **HDR10**. It describes the characteristics of the professional mastering monitor on which the video was color-graded. It contains the following information:

*   **Display Primaries:** The color coordinates (CIE 1931 xy) for the red, green, and blue primaries of the monitor. This defines its **color gamut** (e.g., BT.709, DCI-P3, or BT.2020).
*   **White Point:** The color coordinates for the monitor's white point.
*   **Max/Min Display Mastering Luminance:** The peak brightness (in nits) and minimum black level (in nits) the monitor can produce. For example, a common value for peak brightness is 1000 nits.

**Why it's critical:** Your home TV is almost certainly not identical to the professional $30,000 mastering monitor. By reading this SEI message, your TV learns the "creative boundaries" of the content and can perform intelligent **tone mapping** to adapt the video to its own capabilities, preserving the director's artistic intent as closely as possible.

#### 2. Content Light Level Information (payloadType 144)

This SEI message provides information about the brightness of the video content itself, not the display it was graded on. It contains two values:

*   **`max_content_light_level` (MaxCLL):** The peak brightness of the single brightest pixel in the entire video stream, in nits. For example, a bright specular highlight like a glint of sun on metal might be 4000 nits.
*   **`max_pic_average_light_level` (MaxFALL):** The maximum frame-average light level. It represents the brightest *overall frame* in the video. For example, a shot of a bright, sunny sky might have a MaxFALL of 800 nits.

**Why it's critical:** This data helps the TV's tone mapping algorithm make better decisions. If the TV knows the content's peak brightness (MaxCLL) exceeds its own capabilities, it can compress the highlights gracefully instead of "clipping" them to white, which would lose all detail.

> **HDR10 Explained:** The combination of a video stream using the **PQ (Perceptual Quantizer)** transfer function, **BT.2020** color primaries, and these two SEI messages (**Mastering Display** and **Content Light Level**) is what defines the **HDR10** standard.

#### 3. Alternative Transfer Characteristics (payloadType 147)

While HDR10 (using PQ) is dominant, there's another important HDR format: **HLG (Hybrid Log-Gamma)**. HLG is designed for broadcasting because a single HLG stream can be displayed on both newer HDR TVs and older SDR (Standard Dynamic Range) TVs.

This SEI message is used to signal extra information to an HLG-aware display to optimize playback. Without it, the display just uses a default HLG curve.

#### 4. Film Grain Characteristics (payloadType 19)

As mentioned before, this is an efficiency feature. Instead of trying to compress noisy film grain (which costs a lot of bits), this SEI message provides a set of parameters that describe the grain. The decoder can then use a built-in grain synthesis engine to recreate a similar grain pattern on the fly. This provides a cinematic texture without bloating the file size. While defined in HEVC, this technique is even more central to the newer AV1 codec.

#### 5. Buffering Period (payloadType 0) and Picture Timing (payloadType 1)

These are fundamental for streaming. They provide timing information that allows the client's decoder to manage its buffer correctly. They help ensure that frames are decoded and presented at the correct time, preventing stutter (buffer underrun) or excessive latency.

### User-Registered vs. Unregistered SEI Messages

The HEVC standard provides a way for companies to embed their own proprietary data into the video stream using "unregistered" SEI messages.

A famous example of this is **Dolby Vision**. Dolby Vision's dynamic metadata (which provides scene-by-scene or even frame-by-frame instructions for tone mapping) is often carried within these unregistered SEI messages. A standard HEVC decoder will simply ignore this data, but a Dolby Vision-certified decoder will read it and use it to produce a superior HDR image.

### Practical Example with `x265` and `FFmpeg`

Let's look at the command-line parameters again, but now connect them directly to the SEI `payloadType`.

```bash
ffmpeg -i input.mov -c:v libx265 \
  -x265-params "master-display=G(13250,34500)B(7500,3000)R(34000,16000)WP(15635,16450)L(10000000,1):max-cll=1000,300" \
  output_hdr10.mp4
```

*   **`master-display=...`**: This instructs `x265` to generate an SEI message with **`payloadType` 137** containing the specified mastering display values.
*   **`max-cll=1000,300`**: This instructs `x265` to generate an SEI message with **`payloadType` 144** setting MaxCLL to 1000 and MaxFALL to 300.

When you run this command, `x265` creates the VCL units (the picture) and also carefully crafts and inserts these non-VCL NAL units (the SEI messages) into the final `output_hdr10.mp4` bitstream, ready for any HDR10-compliant player to read.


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

---

<img src="https://github.com/user-attachments/assets/32c1047f-3659-4c44-878b-e2267de0439e" alt="test" width="70%">

---

### Overview: The Structure of an HDR10+ SEI Message

HDR10+ information is embedded within an HEVC **SEI (Supplemental Enhancement Information)** NAL unit. This structure has several layers:

1.  **HEVC NAL Unit Header:** Identifies this packet of data as an SEI message.
2.  **SEI Payload Header:** Defines the SEI message type (`payloadType`) and its size (`payloadSize`).
3.  **HDR10+ Data Payload:** The section containing the actual dynamic metadata.

Now, let's build a concrete byte-level example based on this structure.

### Byte-Level Example (in Hexadecimal)

Below is a hypothetical example of an SEI message carrying the HDR10+ dynamic metadata for a single scene.

```
4E 01 EF 19 B5 00 3C 04 01 01 40 1F 28 F0 8D 80 43 70 50 40 43 82 00 86 43 C0
```

Let's break down what these 27 bytes mean, step-by-step.

---

### Byte-by-Byte Analysis

#### 1. NAL Unit Header (2 Bytes)

```
4E 01
```

*   `4E 01`: This indicates that the NAL unit is a **`PREFIX_SEI_NUT` (NAL unit type 39)**. This is a signal within the HEVC bitstream that says, "SEI information starts now."

#### 2. SEI Payload Header (2 Bytes)

```
EF 19
```

*   `EF`: **`payloadType` = 239 (0xEF)**. This signifies that the SEI message type is 239. Type 239 is reserved for "user-registered" messages, and it has been agreed upon that HDR10+ will use this type.
*   `19`: **`payloadSize` = 25 (0x19)**. This indicates that the total size of the following HDR10+ data payload is 25 bytes.

#### 3. HDR10+ Data Payload (25 Bytes)

This is where the actual HDR10+ information resides.

```
B5 00 3C 04 01 01 40 1F 28 F0 8D 80 43 70 50 40 43 82 00 86 43 C0
```

Let's dissect this part according to the ST 2094-40 standard.

**A. Registration Info (Identifier)**

```
B5 00 3C
```

*   `B5`: **`itu_t_t35_country_code` = 181 (0xB5)**. This is the country code for the United States, as defined by the ITU-T T.35 standard. HDR10+ uses this code.
*   `00 3C`: **`terminal_provider_code` = 60 (0x003C)**. This is a unique number that identifies the organization **"HDR10+ Technologies, LLC"**. In essence, this part unambiguously states, "This data belongs to HDR10+."

**B. Dynamic Metadata**

```
04 01 01 40 1F 28 F0 8D 80 43 70 50 40 43 82 00 86 43 C0
```

*   `04`: **`application_identifier` = 4**. Indicates this is for the HDR10+ application.
*   `01`: **`application_version` = 1**. Signifies version 1 of the HDR10+ metadata.
*   `01`: **`num_windows` = 1**. Means there is one processing window for tone mapping, which typically refers to the entire screen.
*   `40 1F 28 ...` onwards: This is the core of the **scene-by-scene tone mapping information**. These values instruct the TV on how to render the current scene.
    *   **`targeted_system_display_maximum_luminance`**: The target display's peak brightness for which this scene is optimized (e.g., 1000 nits).
    *   **`maxscl`**: The maximum signal values for the R, G, and B channels in this scene.
    *   **`average_maxrgb`**: The average brightness of the frame for this scene.
    *   **`bezier_curve_anchors`, `knee_point_x`, `knee_point_y`**: This is the most critical part. These are the control points that define a **tone mapping curve**. The TV uses these values to generate a non-linear curve to precisely map the source video's luminance range to its own display capabilities. The complex hexadecimal values above are the mathematical parameters for drawing this curve.

### Summary

| Section | Hex Value (Example) | Meaning |
| :--- | :--- | :--- |
| **NAL Header** | `4E 01` | Start of an HEVC SEI message |
| **SEI Header** | `EF 19` | Type 239 (HDR10+), size 25 bytes |
| **HDR10+ Identifier** | `B5 00 3C` | USA (B5), HDR10+ Org (003C) |
| **HDR10+ Metadata** | `04 01 01 ...` | Application info and parameters for the scene's tone mapping curve |

Because this metadata is dynamic, a new SEI message with **completely different byte values** will be embedded in the bitstream whenever the scene in the movie changes—for example, from a dark cave to a bright beach.

Analyzing such a complex byte stream by hand is difficult, which is why professionals use specialized tools like a **bitstream analyzer** to parse this data and display it in a human-readable format.



2. Tool
> `export HDR10PLUS_JSON=/home/bailout/hevc/hdr10plus_metadata.json`

> `export X265_PARAMS="hdr-opt=1:repeat-headers=1:colorprim=bt2020:transfer=smpte2084:colormatrix=bt2020nc:master-display=G(13250,34500)B(7500,3000)R(34000,16000)WP(15635,16450)L(10000000,50):max-cll=1000,300:dhdr10-info=$HDR10PLUS_JSON"`

> `ffmpeg -i hevc_4K60P_bilibili_pq_1.mp4 -vf "scale=180:-2" -c:v libx265 -x265-params "$X265_PARAMS" -tag:v hvc1 output_missile_b.mp4`

