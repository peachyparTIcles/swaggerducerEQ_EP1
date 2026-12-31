# SWAGGERDUCER EP-01

### SPECTRAL ENHANCEMENT // HARMONIC COLOR ENGINE

**Shape your spectrum. Color your sound. Add some SWAG.**

Designed by **peachy parTIcles**

`v1.0.0` · `macOS` · `VST3 / AU` · `C++ / JUCE`

![SWAGGERDUCER EP-01 Interface](./swaggerducerEQ_EP1.jpg)

---

## Overview

SWAGGERDUCER EP-01 is a 10-band parametric equalizer and harmonic color engine designed for modern music production, combining precise frequency shaping with creative tonal enhancement.

Built with C++ and the JUCE framework, EP-01 brings surgical EQ and musical coloration into a single interface, with a distinctive futuristic visual identity inspired by Y2K chrome aesthetics, cyberpunk environments, and outer space.

Designed from a music producer's perspective, SWAGGERDUCER bridges the gap between technical precision and creative expression.

## Features

### 10-Band Parametric EQ

- Low-cut and high-cut filters
- Low-shelf and high-shelf filters
- Six parametric bell bands
- Adjustable frequency, gain, and Q
- Interactive frequency response curve
- Draggable EQ control nodes
- Real-time spectrum analyzer

### SWAG — Harmonic Color Engine

Three independent controls designed to enhance different areas of the frequency spectrum through selective nonlinear processing.

| Control | Frequency Region | Sonic Character |
| --- | --- | --- |
| GRAVITY | 60–150 Hz | Low-end weight, warmth, depth, and harmonic richness |
| PRESENCE | 200 Hz–3 kHz | Midrange definition, density, and forwardness |
| STARDUST | 8 kHz and above | High-frequency air, sparkle, and tonal brightness |

Each control offers an independent intensity range from 0% to 100%, allowing subtle coloration or more pronounced creative enhancement.

The SWAG engine operates after the EQ stage, allowing frequency shaping and harmonic coloration to work together within a unified signal chain.

### Gain Staging & Monitoring

- Independent input and output gain controls
- Stereo input and output level meters
- Output clipping indicator
- Real-time visual feedback

## Sound Design Philosophy

SWAGGERDUCER was developed with contemporary production workflows in mind, particularly alternative R&B, melodic trap, hip-hop, electronic music, and experimental sound design.

GRAVITY brings weight.
PRESENCE brings character.
STARDUST brings atmosphere.

Rather than simply correcting frequencies, EP-01 encourages producers to explore the relationship between spectral balance, harmonic texture, and musical identity.

## Technical Specifications

| Specification | Details |
| --- | --- |
| Version | 1.0.0 |
| Platform | macOS |
| Plugin Formats | VST3 / Audio Unit (AU) |
| Development Language | C++ |
| Framework | JUCE |
| EQ Architecture | 10-band parametric EQ |
| Harmonic Processing | Three selective nonlinear enhancement controls |
| Visualization | Frequency response and real-time spectrum analysis |
| Metering | Stereo input/output with clipping indication |

## Download

The macOS distribution package will be available through the [Releases](../../releases) section of this repository.

The package includes:

- VST3 plugin
- Audio Unit plugin
- README
- Installation Guide

A SHA-256 checksum file is provided alongside the release package for download integrity verification.

## Installation

Extract the downloaded ZIP archive.

### VST3

Copy `swaggerducerEQ_EP1.vst3` into:

    ~/Library/Audio/Plug-Ins/VST3/

### Audio Unit

Copy `swaggerducerEQ_EP1.component` into:

    ~/Library/Audio/Plug-Ins/Components/

Restart your DAW and rescan your plugins if necessary.

Refer to the included Installation Guide for additional information.

## Compatibility & Release Status

- Tested in FL Studio on Apple Silicon macOS.
- Audio Unit validation successfully completed using Apple's `auval` utility.
- ZIP archive integrity and extracted file contents verified.
- Intel Mac hardware and additional DAW compatibility testing are pending.
- Developer ID signing and Apple notarization have not yet been completed.

This initial release is intended for evaluation and testing. Installation behavior may vary depending on macOS security settings and host compatibility.

## About the Developer

**peachy parTIcles**

Music producer, audio engineer, and independent audio software developer.

Exploring the intersection of music production, digital signal processing, creative technology, and visual design.

SWAGGERDUCER EP-01 is the first audio plugin project under peachy parTIcles, bringing together musical intuition, software development, and a personal aesthetic into a functional creative tool.

Developed using C++, JUCE, and AI-assisted programming.

## Feedback & Bug Reports

Feedback, compatibility reports, and feature suggestions are welcome through the Issues section of this repository.

---

Copyright © 2026 peachy parTIcles. All rights reserved.

**ENTERING PEACHY PARTICLES.**
