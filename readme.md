# Using Swap Memory on Raspberry Pi Zero W

PCB FORGE is a project for automating PCB solder pad detection to facilitate precise soldering. The system is built on a Raspberry Pi Zero W and uses OpenCV to process scanned PCB images and detect solder pads.

## Why Swap Memory Was Needed

The Raspberry Pi Zero W has limited RAM (512 MB), which can be insufficient for memory-intensive tasks such as high-resolution image processing with OpenCV. Large PCB scans and the computations required to detect solder pads often exceed the available RAM.

By utilizing **swap memory**, we effectively increased the available virtual memory on the Raspberry Pi. This allowed the OpenCV scripts to run smoothly without crashing due to memory errors, enabling accurate detection of solder pads on the scanned PCBs.

## How Swap Helped in PCB FORGE

- Allowed processing of high-resolution PCB images on limited hardware.
- Prevented memory errors during contour detection and image manipulation.
- Enabled reliable and consistent detection of solder pads for downstream soldering tasks.

---

Using swap memory, the Raspberry Pi Zero W became capable of handling moderately heavy computer vision tasks required for PCB FORGE, despite its hardware limitations.
