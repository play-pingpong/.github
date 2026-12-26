# Security policy

PingPong handles API requests, tokens and passwords, so we take security problems seriously.

## Reporting a vulnerability

Please **don't open a public issue**. Write to [support@playpingpong.app](mailto:support@playpingpong.app) instead, and include:

- which tool is affected, and its version
- the steps to reproduce the problem
- what an attacker could do with it

Please give us a reasonable time to fix the problem before you publish it.

## Supported versions

Fixes are made for the latest version of each tool. The web app always runs the latest version after a reload.

## What to expect from PingPong

- Requests go directly from your device to the server you enter. They never pass through a server of ours.
- The values of secret variables are never written into exported projects or backups.
- History, cookies and environments are stored on your device. In the web app, the history and open tabs can be encrypted with a passphrase. The command line tools store them unencrypted in your home folder.
