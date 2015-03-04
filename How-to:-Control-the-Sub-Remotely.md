Remote control of the Poseidon submarine is pretty straightforward. It is however a complete redesign and rewrite from Gilligan, our previous sub, so almost all of it is different. However, it is pretty easy to do.

1. Ensure that the router is powered on and within range of the submarine. This also means that the sub must not be submerged.
2. Ensure that the submarine is powered on and that the Beaglebone Blacks are running.
3. Connect the Linux laptop to the router.
4. Navigate to the folder containing the Poseidon repository, remote-control branch. Go into the client directory. Right click and open a terminal.
5. _./init.sh_
6. Double click on index.html to open it in Chrome.
7. Use the on-screen controls to remotely control the submarine.
8. If the submarine is not responding as expected, review the on-screen information, or look at the console of the page to see any debugging output from Javascript.