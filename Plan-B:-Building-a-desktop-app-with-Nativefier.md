This is the guide for building the D&D Beyond app for your PC/Mac with Nativefier. Most people are probably better off using the app mode in Chrome.

First you need to setup [Nativefier](https://github.com/jiahaog/nativefier).

What Nativefier is:
> Nativefier is a command-line tool to easily create a desktop application for any web site with succinct and minimal configuration. Apps are wrapped by Electron in an OS executable (.app, .exe, etc.) for use on Windows, Mac OS X and Linux.

Download and extract the source for minimalist-ddb. In the minimalist-dbb folder, enter the below command in the command line:

`nativefier "https://www.dndbeyond.com/" --name "DnDBeyond" --internal-urls ".*?\.dndbeyond\.*?" --inject ./code/userscripts.js --inject ./code/userstyles.css --icon ./icons/black.png`

If you're on Windows, exchange black.png for black.ico. On Mac OS X: black.icns