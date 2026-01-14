# Hardware I use

## Synology DS224+

I had a DS218j since around 2019, but in 2024 I finally upgraded to the [DS224+](https://www.synology.com/en-us/products/DS224+). I did so not only because of the better CPU but also because it can be upgraded with more RAM (it now has 2+4GB) which enables me also to run docker containers and VMs. I'm not sure if I'll keep it as my main server though once I have my proxmox server set-up. If it's the latter it will be used for offsite backups.

Configured Memory & Storage:

- 4GB SODIMM RAM
- Seagate IronWolf 4TB HDD
- [SanDisk Ultra 1TB SSD](https://www.amazon.de/dp/B0B7VM4SRX) - to be upgraded to a 4TB SSD once I can afford it

# Gaming PC

## Case

In 2025 I built my first PC ever from the ground up. Normally I am not a big fan of desktop PCs because they tend to take up much space, but I wanted something that I can expand in the future. At first I was looking for some kind of tower case with lots of bays like the [THERMALTAKE Level 10 GT](https://www.newegg.com/thermaltake-atx-full-tower-level-10-series-secc-computer-case-black-level-10-gt/p/N82E16811133188). But again my taste is too exotic, so I settled for the [Newway NW1](https://www.amazon.de/dp/B0DMFSHX25?amp=). Then in august 2025 I changed my mind again and wanted a smaller case, because I bought an old used Chieftec case I could expand with lots of HDDs and optical drives. I googled for weird and uncommon cases with unique features and immediately fell in love with the first result: the [Jonsbo D31 mesh with screen](https://www.jonsbo.com/en/products/D31meshfupingbanBlack.html):


For now I am really happy with this case. The builtin screen is perfect for docking messengers or monitoring software or as a backup if my primary monitors aren't working. Currently I have it configured to display btop as a wallpaper (via a KDE plugin).

## CPU

[AMD Ryzen 5 5600G - 6x 3.90 GHz AM4](https://www.mtimpex.com/de/amd-ryzen-5-5600g-am4.html)

## GPU

For the GPU I went with the [ASUS Dual Radeon RX 7600 EVO OC Edition 8GB GDDR6](https://www.asus.com/motherboards-components/graphics-cards/dual/dual-rx7600-o8g-evo/) which seemed like a decent middle tier graphics card. It runs even Silent Hill 2 remake pretty well on higher details. As long as you play on Linux of course. On windows the performance was expectedly much worse. It runs smaller LLMs, though not well. For the future I'm planning on getting a GPU with decent vRAM (16GB upwards) to really get good use out of local models.

## Other components

- Motherboard: [ASUS TUF Gaming B550M-PLUS WiFi II](https://www.amazon.de/dp/B09LMQ3ZW8)
- RAM: [Patriot Memory Viper Elite II DDR4 2x32GB](https://amzn.eu/d/12aOWg2)
- PSU: [Toughpower Gt](https://www.otto.de/p/thermaltake-thermaltake-toughpower-gt-750w-pc-netzteil-1x-pc-netzteil-80-plus-gold-C1960426002/)
- CPU cooler: [Thermalright Assassin X 120R Digital Black](https://amzn.eu/d/0xxMnzY)
- Rear fan: [Thermalright TL-S12](https://www.amazon.de/dp/B0C4T6Y3CN?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1)
- [USB PCIe 5 slot expansion card with power delivery](https://amzn.eu/d/duJcDAK)

## Upgrade plans PC

- more powerful GPU for better LLM inference and maybe gaming with raytracing
- Top fans, maybe AIO cooler
- CPU with more powerful iGPU

# Raspberry Pi

I have two RPis: a Raspberry Pi 3 which is currently not in use and a Raspberry Pi 4b 4GB which I currently use as an Arch-Linux server. I'm always having trouble finding good use cases, since I can do most stuff with my NAS already. I tried using it as a retro gaming station, but I hardly used it. So for now I have configured it as a server to experiment. I have WiFi antenna with monitor mode plugged in so I can practice a bit of pentesting. It also runs a [snowflake proxy](https://snowflake.torproject.org/ "I highly recommend installing it in every browser possible. Censorship is getting out of hand at the moment!").

Case is the awesome [GeeekPi Argon One V2](https://amzn.eu/d/1akkjzY) with [M.2 expansion](https://amzn.eu/d/biM5yOl) and an 250GB intenso SSD.

# Proxmox Server

Currently in planning. As mentioned earlier, I've bought a big chieftec tower with many slots and bays. The main idea behind a big tower-server was to be able to put all my old HDDs I have laying around to use. I will set it up as a media ripping station to finally populate my jellyfin library. Maybe I'll install a windows server instance too. What I also wanted to do is setting up a hardware firewall with wazuh or something similar. Though I am not sure if a small Lenovo ThinClient isn't better for that because of power consumption. To be honest, I'm not quite sure yet what I want to do with this server.

## Components

- [MSI B550-A PRO (AMD AM4, DDR4, M.2, USB 3.2 Gen 2, HDMI, ATX Motherboard)](https://amzn.eu/d/a7mh4LY)
- [Mars Gaming MPIII550P, ATX-PSU 550W](https://amzn.eu/d/bC9BsUe)
- [TR Assassin Spirit 120 EVO Black, 120mm PWM Quiet Fan](https://amzn.eu/d/5GSal1r)
- misc. old 2.5" HDDs with various capacities

# Laptop

Lenovo Thinkpad T570. Coming soon.

# Smartphone

Pixel 8 with GrapheneOS.

# Tablet

Pixel Tablet with GrapheneOS. Tried to use it as a laptop replacement. Not really useful for that, since it's media tablet with limited RAM and GrapheneOS and smart launcher seem to eat a lot of RAM.

# Router

Fritzbox 7590 AX from my ISP. Will upgrade to one with OpenWRT support once I can afford it.

# Misc. stuff & gadgets

- [2in1 LightBar](https://www.amazon.de/dp/B0B9HKRYWX) from 4smarts - Webcam and monitor lamp combined
- [Cherry secure board 1.0](https://www.cherry.de/de-de/produkt/secure-board-1-0) - haven't figured out how to configure the certificate for keylogger blocking, but I love the card reader
