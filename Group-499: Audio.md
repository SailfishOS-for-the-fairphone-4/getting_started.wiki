# Audio


When we got started on this project most basic functionalities worked, as seen in \textit{\nameref{appendix:workingmatrix}}. However, when we started working on updating Sailfish OS and getting mobile data to work, somewhere along the line audio stopped working. We only found out about this at the very end of the project and unfortunately, had no time to fix this. 

## What could be the issue?
The fix likely has something to do with the package for audio which is the https://github.com/SailfishOS-for-the-fairphone-4/hidl_audio

This package was not found or created by our team, resulting that we don't know exactly how it works. It probably needs an update so it is able work with the updated version of Sailfish OS. Another possibility is that the problem occurs because, we didn't correctly package the HIDL audio fix in the latstest build. Unfortunately, we didn't have enough time to make a new build and put it to the test.
