# Newsflash API

---
_Last updated: 2025/11/01_

Newsflash is a custom-built project for myself, its purpose is to act as a smart mirror.

A few features are region specific, as it is purpose built just for me and my location, however anybody else is free to take the
code, modify it, and redistribute it provided they follow and retain the MIT License attached.
Including adding more features or editing anything they want. Pull requests are accepted however I can't know for sure
if I'll still be working on this in the future.

Currently, this project mainly focuses on users in the _**United Kingdom**_. 
While it *will* work for users outside the _**UK**_, some features _(such as weather alerts and transport)_ are limited to 
only the _**UK**_ and/or _**London**_.

Pull requests to improve functionalities are welcomed!

If you would like to use or deploy this yourself, you are also welcome, but please be aware technical difficulties may arise often. At the time of writing it has not been fully or even mostly tested.

### Todo (in order of importance)
- [x] Improve error logging. Make errors be returned to users in a simplistic manner
- [ ] Force log file size limit to prevent storage issues
- [ ] Store logs in a designated location (OS dependant; only do it if Linux)
- [ ] Improve WebUI design to be more accessible and stylish
- [ ] Add animations to the WebUI
- [ ] Cache Openweathermap results
- [ ] Cache TFL Train and Bus Results
- [ ] Weather maps (https://openweathermap.org/api/weathermaps)

### Copyright disclaimer
The content featured in this application is copyrighted by other sources including but not limited to;
 - the Government of the United Kingdom
 - Met Office
 - Spotify AB

### Current example of the dashboard
<img width="588" height="330" alt="Image of the Newsflash dashboard" src="https://github.com/user-attachments/assets/1e683fbb-8f78-4f76-8396-75a1ab4f757c" />

