When initially plugged in, the RPLiDAR will usually not be automatically assigned to a dev port as a result of the Jetson kernel not being configured properly. But do not fret, Jetsonhacks has created tutorials for reconfiguring the kernel for the TX1 <a href="http://www.jetsonhacks.com/2016/09/28/build-tx1-kernel-and-modules-nvidia-jetson-tx1/">here</a> and the TX2 <a href="http://www.jetsonhacks.com/2017/03/25/build-kernel-and-modules-nvidia-jetson-tx2/">here</a>.

However, there are a few modifications to the tutorials in order to successfully configure the kernel. In some cases, the Jetson may run from the SSD, so the image would need to be copied over to it. To do so, copy and paste these commands, replace the path to the path of the SSD, and run.

    sudo cp arch/arm64/boot/zImage <insert SSD path here>/boot/zImage
    sudo cp arch/arm64/boot/Image <insert SSD path here>/boot/Image
