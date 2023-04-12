# Using UPC++ on ALCF Sunspot

![ALCF Sunspot](../../img/system-sunspot.jpg)

This document is a continuous work-in-progress, intended to provide up-to-date
information on a public install maintained by (or in collaboration with) the
UPC++ team.  However, systems are constantly changing.  So, please report any
errors or omissions in the [issue tracker](https://upcxx-bugs.lbl.gov).

Typically installs of UPC++ are maintained only for the current default
versions of the system-provided environment modules such as for oneAPI.

This document is not a replacement for the documentation provided by the
centers, and assumes general familiarity with the use of the system.

### General

Environment modules for `upcxx` are installed in
`/lus/gila/projects/CSC250STPM17_CNDA/sunspot/modulefiles`

This installation includes experimental support for Intel GPUs using oneAPI
Level Zero, via the `ze_device` memory kind added in UPC++ 2023.3.0.

Usage is generally similar to the other HPE Cray EX systems in
[site-docs](../site-docs.md): [Perlmutter](perlmutter.md),
[Frontier](frontier.md), [Crusher](crusher.md), and
[Polaris](polaris.md).
However, there are many differences in the details.
If you need any additional information regarding use on this early-access
system, you may [email us](mailto:gasnet-staff@lbl.gov).

----

[Information about UPC++ installs on other production systems](../site-docs.md)

Please report any errors or omissions in the
[issue tracker](https://upcxx-bugs.lbl.gov).
