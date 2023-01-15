# Reverse engineering the 1968 Dubreq Stylophone

## Introduction

The DubReq Stylophone is an icon of English innovation originally made in the UK during 1968 and famously promoted by Rolf Harris until manufacturing was stopped in 1975. The ‘original’ Stylophone has (since 1975) been remade several times, firstly the ‘new sound’ Stylophone which was based around a 555 timer oscillator and more recently as a ‘retro toy’ containing custom electronics.

![](assets/photos/Original%20Stylophone.JPG)

___The original 1968 Stylophone___

This reverse engineering wiki focuses on the original (and in many people’s opinion (including mine) – the best) Stylophone which was based around a programmable uni-junction transistor (UJT) ‘relaxation oscillator’ which gave the Stylophone its unique sound. During the 1970s the 555 timer was introduced and has since completely replaced relaxation oscillators with simpler and cheaper 555 timer based square-wave tone generators.

## Overview

There are a number of circuit diagrams of the Stylophone available on the web, however none of these diagrams seemed to match the Stylophone version I had. Researching on the web revealed that there were at least 3 versions of the original Stylophone. The first had individual resistors controlling the pitch output, then there were two further versions which used ‘resistor modules’ one with white modules and a later one with orange modules. The version I have is the white module version as shown in the following picture:

![](assets/photos/stylophone_internal.jpg)

___The Stylophone board used for Reverse Engineering___

For information about the schematic please see the [schematic and design description](Schematic).  The [original technical documentation](Original-Technical-Documentation) is also available.

## 3D Printable case

The project also includes a 3D printable case for the original Stylophone in OpenSCAD format.  Select the [3D printable case](Case) page for more details.

![](assets/renders/case_top.png)

___A rendering of the Stylophone in OpenSCAD___
