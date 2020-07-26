# Orcasound HLS Archives 

Around 2-3 years of recordings from Orcasound hydrophones are currently archived on AWS S3 in HLS format, organized as described here. 

> NOTE: S3 is a blob storage & not a true filesystem, hence the namespace below the level of a `bucket` is flat unlike a filesystem where heirachical subfolders can be listed & accessed efficiently. 

## Prefix Heirarchy 

S3 still provides the users the option to list & filter using "prefixes" i.e. search & return only paths starting with X. The prefix heirarchy in current use is:

```
S3 bucket: streaming-orcasound-net

Prefix heirarchy:
    rpi_bush_point
    rpi_port_townsend
    rpi_orcasound_lab
        latest.txt
            hls
                1541061134
                1541027406
                    live.m3u8
                        live000.ts
                        live001.ts
                        ...
                        live296/7.ts
                ...

```
Below is a screenshot of what that looks like with an admin view: 

![screenshot of orcasound s3 page showing prefix heirarchy](./static/images/S3-screenshot-1.png)

- Each hydrophone node e.g. `rpi_orcasound_lab` has multiple "subfolder" prefixes (`1541061134` ... etc.) corresponding to a UTC time. 
- This "subfolder" prefix nests a 3-hour recording in HLS format (see below) 
- The `latest.txt` file at the root contains the prefix that is currently streaming in real-time 

## HLS Format

TODO
