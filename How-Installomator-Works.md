## Overview

Installomator is a shell script that downloads software from known locations associated with assigned pieces of software, and installs them on the Mac running the script. Like many things that sounds simple, it's actually quite complex. The script has many flags, labels and controls, as well as subroutines for download, evaluation, installation, notification and logging. Running the script with a single label attached -- `/usr/local/Installomator/Installomator.sh googlechrome` -- will result in the following behavior:

1. Download the object at the URL assigned to the `googlechrome` label
2. Evaluate the metadata in the label against the downloaded object
3. Evaluate the device's current situation to determine the installation behavior
4. If necessary, install the software from the 