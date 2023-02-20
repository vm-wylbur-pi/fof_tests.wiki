
Invaluable manufacturer docs: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference

## RTOS (the operating system of the board)

Key quote:

> The “PRO_CPU” and “APP_CPU” aliases for CPU0 and CPU1 exist in ESP-IDF as they reflect how typical IDF applications will utilize the two CPUs. Typically, the tasks responsible for handling wireless networking (e.g., WiFi or Bluetooth) will be pinned to CPU0 (thus the name PRO_CPU), whereas the tasks handling the remainder of the application will be pinned to CPU1 (thus the name APP_CPU).

So it's no accident that they use two cores on a system with wifi support.  I think we should follow this pattern. If there's a separate audio control task, it would probably go on CPU0 too.


> Almost all Arduino applications just have a setup() and a loop() function. Because the ESP32 runs FreeRTOS, it is quite capable of multitasking.

Different levels of close-to-the-metal. As you go down the list, it gets easier, with performance penalties.

   1. [Espressif's development environment](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html) and C++.  Get full access to all system APIs

   2. Use Arduino with the Esp32 core

   3. Use Platformio

   4. Use micropython

I think #1 is probably too much effort. I don't know much about #2 vs #3.  $4 would be nice, but it would need to support access to the system libraries for networking, using multiple cores, IPC, etc.

## IPC

There are at least two ways to coordinate between tasks.  The esp32 uses symmetric multiprocessing (SMP), which mean a common memory space.  There could be shared buffers for exchanging data.  There's also an RTOS system call for sending messages between tasks.

## Programming Languages

The ideal situation would probably be having as much as possible in micropython, to make development easier.  Feasibility depends on whether:

 * We can use the RTOS APIs to start different tasks on different cores.  It might be that micropython has to be singlethreaded or something, limited to one core.

 * How feasible is it to mix languages?  Can we have a main application that starts up LED control on one core, and a micropython instance in the other core? 

 * Just how much advantage is there to writing the networking, audio handling, and coordination code in python anyway?



