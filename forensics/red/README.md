# RED
> Forensics

### Description
> RED, RED, RED, RED
>
> Hint 1: The file carries text its author typed into it by hand. Read the file's chunks before you touch a pixel, and treat what you find there as an instruction rather than as decoration.
>
> Hint 2: Read the first letter of each line of the text you found. It is not there for its literary merit. Use all four channels. The image has four, and a script or tool that assumes three drops a quarter of the stream and gives you nothing that decodes.
> 
> Hint 3: Every row of the image carries the same payload, so a single scanline holds all of it. Reading the whole image and concatenating gives you the same thing over and over, which looks like a bug and is not one. A correct read of one row gives sixty-four printable characters. The two equals signs on the end are telling you that what you are holding is still an encoding and not the flag, so there is one more step after the pixels.


### Solution
This challenge provides us with an image, `red.png`. Fetching the image and opening it, we can see it's just a red square. Running `strings` on the file shows the following text:

```
IHDR
tEXtPoem
Crimson heart, vibrant and bold,
Hearts flutter at your sight.
Evenings glow softly red,
Cherries burst with sweet life.
Kisses linger with your warmth.
Love deep as merlot.
Scarlet leaves falling softly,
Bold in every stroke.x
IDATx
IEND
```

If we grab the first letter of each line, we see this:

`I CHECK LSB II`

Looking into the structure of a PNG image, we can see that it consists of different sections, denoted by different strings (e.g., IHDR, IDATx) and pixels, each of which consist of RGBA values.

You can use LSB stegonagraphy to encode data in really cool ways, where essentially the LSB is used to encode data, and if you gather up these LSBs 8 bits at a time, you can find the corresponding ASCII. The trick is figuring out which LSB is used to encode the information. In this case, we're given that info in the text/data section.

We can use something like Pillow to programatically inspect each channel and decode the data.

Another approach is to just the `zsteg` tool to inspect PNG files for hidden content.

`zsteg -a red.png`

This will output some info, among which will be a base64 encoded string. If we decode this, we arrive at our flag.

### Flag
`academy{r3d_1s_th3_ult1m4t3_cur3_f0r_54dn355_}`
