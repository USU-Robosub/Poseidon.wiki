Remote control of the Poseidon submarine is pretty straightforward.

1. Ensure that the router is powered on and within range of the submarine. This also means that the sub must not be submerged.
2. Ensure that the submarine is powered on and that the Beaglebone Blacks are running.
3. Connect the Linux laptop to the router.
4. Navigate to the folder containing the Poseidon repository, remote-control branch. Go into the client directory. Right click and open a terminal.
5. _./init.sh_
6. Leave that script running, then double click on index.html to open it in Chrome.
7. Use the on-screen controls to remotely control the submarine.
8. Upload Ruby via the text box at the bottom. Note that there is a RubyPrefix.rb file that will set most stuff up for you, so you may already have the variables you need. The prefix file and your code will be appended together and run as one.
9. It is often helpful to look at the output of the webpage console for debugging information. This can also tell you if the sub is not available.