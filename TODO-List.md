TODO
* Improved LLSEC with multiple keys and run-time security managements
* LLSEC support for automatic dual-op mode
* DTLS support for CoAP _**(Work in progress)**_
* TSCH support on iot-u10/Re-mote
* New clock configuration for CC2538
* Adaptive CCA threshold for radio driver _**(Work in progress)**_
* Derived LWM2M server address from RPL root information
* Use non-storing mode as default (or at least as Make option).

Done
* Add a command line option for sparrow-border-router to enable netscan's beacon response
* Rebase Sparrow to latest Contiki (again)
* Add a board type for CC2538EM in 'Felicia' platform _**(Done)**_
* Cleanup naming of ``WITH_<FEATURE>`` and ``HAVE_<FEATURE>`` in all makefiles and code. In make it should be ``MAKE_WITH_<FEATURE>`` and in C files WITH_``<FEATURE>``.
