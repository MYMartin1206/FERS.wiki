## Introduction

FERS is the Flexible, Extensible Radar and Sonar Simulator. It aims to simulate the behaviour of next generation radar and sonar systems. FERS has been under active development since March 2006, and is neither feature complete nor fully tested.

## Using the FERS Software

FERS takes an XML description of a scene, with one or more transmitters, one or more receivers and zero or more targets. Using the parameters (such as sample rate, carrier frequency, etc) defined in the XML script, FERS generates the waveform that the receivers will see.

FERS works with any arbitrary number of receivers and transmitters (monostatic and multistatic), works with continuous wave and pulsed radar systems, and can simulate a radar using any pulse shape. The simulator currently simulates the amplitude, phase, Doppler and noise effects of a radar system. Simulation of other channel effects (such as multipath, fading, scattering, etc) is currently being considered.

## Features

The features which are currently implemented in FERS are:

* Creation of returns from arbitrary pulse shapes
* Simple propagation, doppler and phase model
* Modelling of Multistatic and Monostatic radar systems
* Modelling of CW and Pulsed radars
* Export to CSV, XML and HDF5 file formats
* Proper range-gate and timing for pulsed radars
* Modelling of 1/f noise on local oscillators
* Effects of multipath propagation

## Authors

FERS was initially written by Marc Brooker and published in 2008. Significant modifications have since been made by Craig Tong, Stephen Paine, Darryn Jordan, and Yaaseen Martin.

## Acknowledgements

Thanks are extended to the authors of TinyXML, FFTW, CMake, and Boost for making their excellent software freely available.

## Copyrights

FERS is covered by the following copyright notice. Should you wish to acquire a copy of FERS not covered by these terms, please contact the Department of Electrical Engineering at the University of Cape Town.

Please note that this copyright only covers the source code, program binaries and build system of FERS. Any input files you create and results created by the simulator are not covered by this notice and remain copyright of their original author. This copyright notice does not cover the source code of tinyxml (found in the "tinyxml" directory). Please see the file readme.txt in that directory for a copyright notice for that code. TinyXML can, however, be freely distributed along with the code of FERS.

FERS - The Flexible Extensible Radar Simulator
Copyright (C) 2006 Marc Brooker and Michael Inggs

This program is free software; you can redistribute it and/or modify it under the terms of version 2 of the GNU General Public License as published by the Free Software Foundation. This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program; if not, write to the Free Software Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA  02110-1301 USA