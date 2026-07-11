# Hidden in Plainsight
> Forensics

### Description
> You’re given a seemingly ordinary JPG image. Something is tucked away out of sight inside the file. Your task is to discover the hidden payload and extract the flag.
>
> Download the jpg image [here](https://challenge-files.picoctf.net/c_amiable_citadel/6955bb058ab90c0306b3590016580809f527ff60d495fcee215a54f841bb9c32/img.jpg).

### Solution
Using exiftool to view metadata for ideas, we can see the comment field contains a base64 string (steghide:cEF6endvcmQ=) that when decoded, says "steghide:pAzzword".

Googling "steghide", it's an online tool. It seems we have to use steghide to extract the encrypted message it stored within this file, then decrypt it with the given password (pAzzword).

`steghide extract -sf img.jpg`

### Flag
`picoCTF{h1dd3n_1n_1m4g3_f051f2e8}`
