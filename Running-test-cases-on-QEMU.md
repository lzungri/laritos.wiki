# Running test cases on QEMU

To execute the kernel test cases you need the same `launcher.py` script you use to run the OS under QEMU. This time, though, you'll have to enable the test infrastructure configuration and rebuild the OS.

## Turning Test cases framework on

To enable the test infrastructure, run the following command:
   ```
   cd $LARITOS
   CROSS_COMPILE=arm-none-eabi- make menuconfig
   ```
Then, go to the `Testing` menu and check the `Enable kernel testing` option. That will display a new menu called `Test`, which will allow you to enable test cases individually or as a group by checking the `Select all` option.

<p align="center">
    <img src="https://github.com/lzungri/laritos/wiki/resources/testconfig.gif" width="600">
</p>

## Building OS with test framework enabled

Once you are done choosing the test cases to run, it's time to build the OS with:
   ```
   CROSS_COMPILE=arm-none-eabi- make
   ```

## Running test cases

Your kernel is now ready to run in test mode, just type:
   ```
   $LARITOS/tools/qemu/launch.py
   ```

This time, instead of launching a shell as usual, the kernel will spawn a new kernel process that will run the test cases and print a report at the end

<p align="center">
    <img src="https://github.com/lzungri/laritos/wiki/resources/testrun.gif" width="600">
</p>


Don't freak out if you see error messages in the output, those are the tests engaging in malicious activities.
