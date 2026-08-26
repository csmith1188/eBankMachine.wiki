<html>
<body>
<!--StartFragment--><html><head></head><body><h1>eBank Machine OTA Firmware Updating</h1><p>This guide explains how to compile the eBank Machine firmware and upload the resulting firmware to the physical eBank Machine through its OTA web interface.</p><h2>1. Open the eBank Machine Project</h2><p>Open <code inline="">eBankMachine.ino</code> in Arduino IDE.</p><p>Before compiling, make sure the correct <strong>ESP32 board package</strong> is installed.</p><p>In Arduino IDE:</p><p><strong>Tools → Board → Boards Manager</strong></p><p>Search for:</p><pre><code class="language-text">esp32
</code></pre><p>Install the required ESP32 board package.</p><h2>2. Install Required Dependencies</h2><p>Open <code inline="">eBankMachine.h</code>.</p><p>The <code inline="">#include</code> statements near the top of the file identify the libraries required by the project.</p><p>Make sure each required library is installed.</p><p>In Arduino IDE:</p><p><strong>Library Manager</strong> → search for each library by name.</p><p>Use the exact library names required by the project. If the compiler reports another missing dependency, install that dependency before continuing.</p><h2>3. Enable Verbose Compilation Output</h2><p>To locate the compiled firmware files, enable verbose compilation output.</p><p>Go to:</p><p><strong>File → Preferences</strong></p><p>Under:</p><p><strong>Show verbose output during:</strong></p><p>enable:</p><pre><code class="language-text">☑ compile
</code></pre><p>This will show the location of the compilation output on your computer.</p><h2>4. Compile the Firmware</h2><p>Click the <strong>Verify</strong> button (the check mark) in Arduino IDE.</p><p>Allow the project to finish compiling.</p><p>If compilation fails because a library or other dependency is missing, install the dependency reported by the compiler and compile again.</p><p>Do not proceed with the OTA update until the firmware compiles successfully.</p><h2>5. Locate the Compiled Firmware</h2><p>After compilation, use the location shown by Arduino IDE's verbose output to find the compiled files.</p><p>The compiled folder is normally a temporary folder with a name consisting of letters and numbers.</p><p>Inside that folder, locate the firmware <code inline="">.bin</code> file.</p><p>For the eBank Machine, the file to use is:</p><pre><code class="language-text">eBankMachine.ino.bin
</code></pre><h3>Important</h3><p>Use the main firmware <code inline="">.bin</code> file.</p><p>Do <strong>not</strong> use files with names such as:</p><pre><code class="language-text">eBankMachine.ino.bootloader.bin
eBankMachine.ino.partitions.bin
</code></pre><p>The correct firmware file is the one without <code inline="">.bootloader</code> or <code inline="">.partitions</code> in its name.</p><h2>6. Open the eBank Machine OTA Interface</h2><p>The OTA interface is hosted by the physical eBank Machine.</p><p>Open:</p><pre><code class="language-text">http://digipog-kiosk.local/serverIndex
</code></pre><p>This webpage is connected directly to the physical eBank Machine and provides the firmware update interface.</p><p>The eBank Machine must be connected to the network and reachable from the computer running the browser.</p><h2>7. Enter the OTA Password</h2><p>The OTA password is stored in:</p><pre><code class="language-text">config.cpp
</code></pre><p>The password is:</p><pre><code class="language-text">E_banks
</code></pre><p>Enter the password on the OTA page when prompted.</p><h2>8. Upload the Firmware</h2><p>In the OTA interface, select:</p><pre><code class="language-text">eBankMachine.ino.bin
</code></pre><p>from the compiled output folder.</p><p>Make sure you are uploading the main firmware <code inline="">.bin</code> file and <strong>not</strong> the bootloader or partitions file.</p><p>Start the firmware update from the OTA webpage and wait for the upload and update process to complete.</p><p>Do not disconnect or power off the eBank Machine while the firmware is being updated.</p><h2>Quick Reference</h2>
Step | Action
-- | --
1 | Open eBankMachine.ino in Arduino IDE
2 | Install the required ESP32 board package and libraries
3 | Enable verbose compilation output
4 | Verify/compile the firmware
5 | Locate eBankMachine.ino.bin
6 | Open http://digipog-kiosk.local/serverIndex
7 | Enter the OTA password from config.cpp
8 | Upload eBankMachine.ino.bin

</code></pre></body></html><!--EndFragment-->
</body>
</html>