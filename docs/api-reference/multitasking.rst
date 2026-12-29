Multitasking
============

.. currentmodule:: evo

Multitasking lets a program do several things at once, for example drive while
it beeps and watches a button. It works as it does in Pybricks.

It needs **firmware 2.0.0 or newer**. Awaiting a motor move needs an
**EvoX1EV2**: see :ref:`multitasking-x1e`.

.. code-block:: python

   from evo import *

   hub = EvoHub()
   left = EvoMotor(Port.M2, Direction.COUNTERCLOCKWISE, type=EVOMotor200)
   right = EvoMotor(Port.M1, type=EVOMotor200)
   robot = EvoMotorPair(left, right, wheel_diameter=64, axle_track=124)

   async def drive():
       await robot.straight(300)
       await robot.turn(180)
       await robot.straight(300)

   async def beeps():
       while True:
           await hub.speaker.beep(800, 100)
           await wait(500)

   async def main():
       # The beeps never end by themselves, so the driving ends the race.
       await multitask(drive(), beeps(), race=True)

   run_task(main())

Writing tasks
-------------

A task is a function that starts with ``async def``. Inside it, put ``await``
in front of every call that takes time. ``run_task()`` runs the main task, and
``multitask()`` runs several tasks together.

.. py:function:: run_task(task)

   Run a task to the end and return its result. Only one can run at a time.
   ``run_task()`` without a task tells whether one is running.

.. py:function:: multitask(*tasks, race=False)

   Run tasks together and wait until all of them have finished. It returns their
   results, in order. With ``race=True`` it ends when the first task finishes.
   The others are cancelled and their result is ``None``. Await it.

   .. code-block:: python

      # Drive 1000 mm, but give up after 2 seconds.
      await multitask(robot.straight(1000), wait(2000), race=True)

.. py:function:: maybe_async(function)

   Use it above an ``async def`` that you also want to call without
   ``run_task()``.

   .. code-block:: python

      @maybe_async
      async def square():
          for side in range(4):
              await robot.straight(200)
              await robot.turn(90)

      square()        # on its own
      # await square()  inside a task

What you can await
------------------

* :py:func:`wait`
* ``EvoMotor``: ``run_time()``, ``run_angle()``, ``run_target()`` and
  ``run_until_stalled()`` (EvoX1EV2)
* ``EvoMotorPair``: ``straight()``, ``turn()``, ``arc()``, ``arc_distance()``,
  ``moveDegrees()``, ``runDegrees()`` and ``moveTime()`` (EvoX1EV2)
* ``hub.speaker.beep()``
* ``EvoColorSensor``: ``hsv()``, ``rgb()``, ``color()``, ``light()`` and
  ``reflection()``
* ``EvoUltrasonicSensor.distance()``
* ``EvoLineSensor``: ``read()`` and ``read_all()``

Outside ``run_task()`` these calls work without ``await``, as before, so older
programs do not change.

Rules to remember
-----------------

**Tasks take turns.** Only one runs at any moment. The others get a turn when it
reaches an ``await``. A loop needs one, such as ``await wait(10)``. A call that
cannot be awaited, such as ``time.sleep()``, stops every task until it returns.

.. code-block:: python

   async def watch_button():
       while Button.CENTER not in hub.buttons.pressed():
           await wait(10)

**Do not forget** ``await``. Without it, a move starts but the task does not
wait for it, and ``wait()`` or a sensor reading does nothing useful.

**Use each motor in one task at a time.** A new command for a motor replaces
the move it was making. The task that awaited the old move carries on as if the
move had finished, with no error. A motor pair uses both of its motors. A new
beep also ends the one before.

**A cancelled move stops.** When a task loses a race, its motors coast.

.. _multitasking-x1e:

EVOX1P and EVOX1E
-----------------

``run_task()``, ``multitask()``, ``wait()``, beeps and sensor readings work on
these boards. Motor moves cannot be awaited: call them **without** ``await``.
Every other task stops until the move has finished.
