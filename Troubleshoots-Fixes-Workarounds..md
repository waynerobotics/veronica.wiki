# Troubleshoots, Fixes or Workarounds.

Use this page to document any issue that you came across and a fix or workaround to resolve it if you found any. It might help future team members. If issues are time-dependent, add a time tag before in the heading (Example: _[May 4th 2020] I found this issue.._). 

---

### Errors
1. **[Nov 5th 2020] Running urg_node installed via apt on 20.04 Noetic results in a 'Segmentation Fault'**

    * The issue is mentioned [here](https://github.com/ros-drivers/urg_node/pull/77). The pull request was merged [here](https://github.com/ros-drivers/urg_node/pull/77/commits/bddec98ab72d3f140c531f97fe67977be814c579#diff-06f97d9a363a762c01a62f4db70b9019e6b7bc58b04647360c6408c352b6a766) but the error still exists if you install with apt.
    * _**Fix:**_ Clone directly from the [official github repo](https://github.com/ros-drivers/urg_node) and build in your local workspace if the issue still exists. The kinetic-devel branch worked on ROS Noetic.

2. **Git push results in “Could not find username for 'https://github.com': Success ”**

    * Generate ssh key [here](https://docs.github.com/en/enterprise/2.17/user/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and use `git config --global url.ssh://git@github.com/.insteadOf https://github.com/`.
    * Solved using an answer from [stackoverflow](
https://stackoverflow.com/questions/59797272/receiving-fatal-could-not-read-username-for-https-github-com-terminal-prom).

3. **Arduino ROS_lib library not allowing ROS Serial to compile due to <cstring> error in msg.h file**

   * Clone msg.h file form the official rosserial library from the package manager since it has no instance of <cstring> library. 
   * Placed original msg.h file in documents in case it needs to be reverted back to the original. 


