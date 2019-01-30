This is the guide for building the D&D Beyond app for your PC/Mac.

## Download and setup Nativefier
First you need to setup [Nativefier](https://github.com/jiahaog/nativefier).

As described by Nativefier project:
> Nativefier is a command-line tool to easily create a desktop application for any web site with succinct and minimal configuration. Apps are wrapped by Electron in an OS executable (.app, .exe, etc.) for use on Windows, macOS and Linux.

Installing Nativefier is done with the Node.js Package Manager (npm), so you need to download and install Node.js. On (Debian-based) Linux, this is as easy as
`sudo apt install npm`

CLI:

`nativefier "https://www.dndbeyond.com/" --name "DnDBeyond" --internal-urls ".*?\.dndbeyond\.*?" --inject ./code/userscripts.js --inject ./code/userstyles.css --icon ./icons/black.png`

WIP