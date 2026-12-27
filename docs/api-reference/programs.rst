Programs on the board
=====================

Program menu
------------

On the EvoX1P and EvoX1EV2, with an OLED connected, the board starts with a menu
of the programs in ``/programs``. The left and right buttons choose one and the
centre button runs it. A ``main.py`` in the root folder does not run on these
two boards. Ctrl-C leaves the menu.

Programs are stored as ``/programs/<name>/main.py``, with any modules they
import beside it.

Downloading
-----------

On the EvoX1EV2 a download over Bluetooth or USB does not restart the board. The
connection stays up, a running program and its motors are stopped, and the new
program starts by itself. When it ends, the menu has it selected. Timers or pins
that a program set up itself can stay active until the reset button is pressed.

Stopping a program
------------------

On the EvoX1P and EvoX1EV2 a connected app can stop the running program over
Bluetooth or USB. The motors stop, the servos are let go, the menu comes back
and the connection stays. A program that catches the interrupt (a bare
``except:``) is interrupted again, and after 2.4 s the board restarts, which
drops the connection. The EvoX1E cannot be stopped this way: use its reset
button.

Seeing what a program prints
----------------------------

While a computer is connected over Bluetooth, everything printed, errors
included, is also sent to it. This works on all Evo boards and needs an app that
shows the text. A program that prints faster than about 6 KB a second loses the
oldest text.

Deleting programs
-----------------

.. note::

   Deleting is newer than the v2.0.0-beta.1 release. It is in the
   `test builds <https://ljk1331ljk.github.io/EVO-micropython/test/>`_.

On the EvoX1P and EvoX1EV2, select a program in the menu, hold the centre button
for 1.5 s, choose **Yes, delete** with the left or right button and press the
centre button. **No** is selected to begin with. A short press still runs the
program, when the button is let go.

An app that supports it can also list and delete programs over Bluetooth or USB,
on all Evo boards. A running program has to be stopped first. Deleting cannot be
undone.
