# Overview
This page is dedicated to providing notice for security issues that affect indi-allsky.

## Recommended Distributions
The following distributions are recommmended if you want to be fully security hardened:
* Debian 11
    * Raspbian 11
* Ubuntu 22.04
* Ubuntu 20.04

The following distributions cannot have all Python vulnerabilities fully resolved and should not be made Internet facing.  Hosting on a home network or behind a firewall should be sufficient.
* Debian 10
    * Raspbian 10
    * Astroberry 2.0.4
* Ubuntu 18.04

## Python 3.7 (Debian/Raspbian 10)
Python 3.7 will go end of life in June 2023.  Python modules necessary for indi-allsky have already stopped supporting this python release and the functional modules have known security vulnerabilities that cannot be fixed.

### Astroberry 2.0.4
Astroberry 2.0.4 is based on Raspbian 10 and runs Python 3.7.  It is vulnerable to the issues above.

## Python 3.6 (Ubuntu 18)
Ubuntu 18.04 Bionic is end of support as of June 2023.  While extended support is available for the distribution, Python 3.6 is end of life as of December 2021.  The Python modules required for indi-allsky have stopped supporting Python 3.6 in their latest releases and the functional versions have known security vulnerabilities that cannot be fixed.
