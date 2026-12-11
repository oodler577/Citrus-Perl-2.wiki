# Citrus Perl

Citrus-Perl-2 is an independent recovery of Citrus Perl, Mark Dootson’s desktop Perl distribution for Windows, Linux and Mac OS X. Citrus Perl supplied a complete Perl installation with wxPerl already built, plus tools for placing the runtime at a destination of your choice and passing it on with an application.

- [History and architecture](History-and-Architecture) describes the releases, source layout, runtime and build system.
- [Use the original release](Use-the-Original-Release) covers downloading, relocating, opening the right Perl shell, launching a demo and creating an application distribution.
- [Recovery and update log](Recovery-and-Update-Log) records the upstream revisions, surviving downloads, verification results and how future changes will be documented.
- [Restored Citrus Utilities on Windows](Citrus-Utilities-on-Windows) covers the splash, runtime checks, custom ZIPs, and dependent EXEs.
- [Windows modernization](Windows-Modernization) documents the version profiles, Windows build commands and validation results.

## Packaging an application with Cava

Citrus Perl supplied the Perl and wxPerl development environment. Mark Dootson's Cava Packager could take an application developed in that environment and assemble it with its runtime, native libraries, and resources for delivery. Start with the original Citrus release for the historical workflow. [Citrus Perl and Cava recovery guide](https://github.com/oodler577/Cava-Packager-2/wiki/Citrus-Perl-and-Cava)

## Repository branches

- [`current` — modernization and releases](https://github.com/oodler577/Citrus-Perl-2/tree/current) is the default branch and the source for updated releases.
- [`main` — recovered Citrus Perl trunk](https://github.com/oodler577/Citrus-Perl-2/tree/main) holds the original source imported from Subversion. Start here to browse the recovered code.
- [`archive/svn-root` — full Subversion history](https://github.com/oodler577/Citrus-Perl-2/tree/archive/svn-root) preserves the SVN repository root and all 32 revisions with changes, including the original tag creation records.

[Primary upstream repository](https://sourceforge.net/p/citrusperl/code/HEAD/tree/) · [Original release downloads](https://sourceforge.net/projects/citrusperl/files/) · [Citrus-Perl-2 source](https://github.com/oodler577/Citrus-Perl-2)
