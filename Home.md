PMIx Reference RunTime Environment (PRRTE) (Pronounced: _purr_-_tay_)

===========================================================================

PRRTE is the PMIx Reference Run Time Environment - a runtime environment containing the reference implementation and capable of operating within a host environment. PRRTE provides an easy way of exploring PMIx capabilities and testing PMIx-based applications outside of a PMIx-enabled environment by providing a “shim” between the application and the host environment that includes full support for the PMIx Standard. The intent of PRRTE is not to replace any existing production environment, but rather to enable developers to work on systems that do not yet feature a PMIx-enabled host environment or one that lacks a PMIx feature of interest. Instructions for downloading, installing, and using PRRTE are available on the community’s web site [here](https://openpmix.github.io/code/getting-the-pmix-reference-server)

NOTE:
The project is formally referred to in documentation by "PRRTE", and
the GitHub repository is "prrte". However, we have found that most users do not like typing the two
consecutive "r"s in the name. Hence, all of the internal API symbols,
environment variables, MCA frameworks, and CLI executables all use the
abbreviated "prte" (one "r", not two) for convenience.

===========================================================================



Documentation Needing to be Written

===================================

[prterun with personalities](https://github.com/openpmix/prrte/issues/931)

[Variety of additional documentation items](https://github.com/openpmix/prrte/issues/830)

[Improve documentation of "span" qualifier](https://github.com/openpmix/prrte/issues/674)

Proposed Extensions

===================

[Prune the DVM](https://github.com/openpmix/prrte/issues/879)

[Bootstrap Mode](https://github.com/openpmix/prrte/issues/878)

[Reenable Singulariy support](https://github.com/openpmix/prrte/issues/875)

[Custom --help/--version per schizo personality](https://github.com/openpmix/prrte/issues/861)

[Add IBM CSM support](https://github.com/openpmix/prrte/issues/804)

[LSF provided affinity is not supported](https://github.com/openpmix/prrte/issues/791)

[Add ordered pe-list option to mapper](https://github.com/openpmix/prrte/issues/696)

[Environment propagation per app context](https://github.com/openpmix/prrte/issues/607)

[Support for SIGHUP in tools](https://github.com/openpmix/prrte/issues/404)

[Extend IPv6 support](https://github.com/openpmix/prrte/issues/394)

[Support empty relative node specifier in rankfiles](https://github.com/openpmix/prrte/issues/807)

[Make debugger examples more robust](https://github.com/openpmix/prrte/issues/910)
