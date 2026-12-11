# Windows modernization

The Windows Utilities preview uses Wx 3.011 and wxWidgets 3.2.8 on Perl 5.42.3 and 5.44.0. [Utilities build and usage](Citrus-Utilities-on-Windows). The records below describe the first runtime preview and its build history.

The Windows x64 port uses the historical release 031 as its reference. The work is on [modernize/perl-build-profiles](https://github.com/oodler577/Citrus-Perl-2/tree/modernize/perl-build-profiles). The branch builds Perl from upstream source with MinGW-w64 UCRT. It then builds the recovered Citrus launcher templates, wxPerl and SQLite against the newly installed interpreter.

## Build with a selected Perl

[Build modern Perl on Windows](https://github.com/oodler577/Citrus-Perl-2/blob/modernize/perl-build-profiles/docs/Build-Modern-Perl-on-Windows.md) gives the commands to reproduce the tested 5.42.3 and 5.44.0 builds from the recorded source commit. It covers pinned inputs, core and native module tests, launcher linking, relocation and adding a new upstream Perl profile.

Install 64-bit PowerShell 7, Git and 7-Zip. Windows `curl.exe` and `tar.exe` fetch and unpack the sources. Run the script from the repository checkout. The build root needs a local Windows path without spaces because it is passed to the upstream makefile. Use a fresh directory for a retry.

```powershell
pwsh -NoProfile -File ./build/Build-WindowsPerl.ps1 -PerlVersion 5.42.3 -BuildRoot C:\citrus-build -Jobs 4 -WithWx
pwsh -NoProfile -File ./build/Build-WindowsPerl.ps1 -PerlVersion 5.44.0 -BuildRoot C:\citrus-build -Jobs 4 -WithWx
```

The two commands share one set of build logic and use version-specific directories. `build/windows-x64.json` records the Perl versions, source URLs and SHA-256 digests, patch sets, toolchain, module sources and Citrus release number. The default Perl release is 5.44.0. The CI matrix is generated from the same profile. The script's transcript and `perl -V` go under the selected build's `logs` directory. By default the script builds the interpreter and native launcher templates. `-WithWx` adds the verified wxPerl and SQLite sources and GUI and database smoke checks.

To rehearse an upgrade, add a new Perl entry with the exact tarball URL, digest and applicable patch sets. Use the same toolchain and module pins for the first attempt. Run the same command with the new version. Check the core test result, launcher link, Wx GUI timer, SQLite reopen and moved-tree checks. Interpreters in different release series get independent XS builds.

## Package a modern Citrus application

The Windows x64 runtime preview offers Perl 5.42.3 and 5.44.0. [Runtime preview downloads](https://github.com/oodler577/Citrus-Perl-2/releases/tag/v0.1.0-runtime-preview.1)

The rebuilt Citrus launcher can start a wxPerl application from a private Citrus runtime. The companion application guide shows how to stage that tree and produce a portable ZIP or an Inno Setup installer. It also records the original Cava console's rejection of modern Perl during the compatibility test. [Modern Citrus application packaging](https://github.com/oodler577/Cava-Packager-2/wiki/Modern-Citrus-Application-Packaging)

## Run the historical binary check

The historical smoke script downloads and verifies the original x64 release. It extracts the runtime, runs its relocator and checks that the resulting Perl and Wx match the archive. The GUI timer and SQLite test exercise both native bindings.

```powershell
pwsh -NoProfile -File ./build/Test-Citrus031.ps1 -Root C:\citrus031
pwsh -NoProfile -File ./build/Test-Citrus031Packaging.ps1 -Root C:\citrus031
```

The second command exercises the recovered launcher and distribution APIs. It extracts the resulting application archive to a fresh recipient directory and compares the launcher's reported runtime with that directory.

## Build records

| Stage | Reference |
| --- | --- |
| Release 031 on native Windows Server 2022 | The archive digest, relocation, Perl 5.24.1, Wx 0.9929, wxWidgets 3.0.2, GUI timer and SQLite query passed. [Native smoke job](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47952338713/job/147093369382) |
| Original application packaging on Windows | The original Citrus Utilities APIs created a dependent GUI launcher and a 57,892,401-byte custom archive. The archive extracted successfully, and the recipient Perl reported the extracted runtime as its Citrus root. The GUI launcher timed out. A console launcher isolated the startup failure to Windows status `0xC0000135` for a missing DLL. [Packaging job](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47954463540/job/147100739444) · [Console diagnosis](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47956529319/job/147107798680) |
| Dependent-launcher DLL | The 031 private assembly manifest lists `libwinpthread-1.dll`, which `libstdc++-6.dll` imports. The archive only puts it in `bin`. After copying it to `apps/CPerlDepExec` in a test tree, Wine executed the GUI launcher and the receipt identified its own runtime, Perl 5.24.1, Wx 0.9929 and DBI 1.636. The build now supplies the DLL at the assembly's expected path. On native Windows this let the console probe start. That run still referenced the creator tree, so the validation script now writes the same archive configuration as the Create Distribution panel and moves the creator tree away during the recipient check. [Assembly fix](https://github.com/oodler577/Citrus-Perl-2/commit/0aaee4f) |
| Original end-to-end packaging check | On Windows Server 2022, the Utilities code created a fresh archive. A separate recipient tree extracted and relocated it, received the missing DLL, and ran both console and GUI launchers while the creator tree was unavailable. Both receipts reported `C:/citrus031/recipient/perl`, Perl 5.24.1, Wx 0.9929 and DBI 1.636. [Passing recipient job](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47959484352/job/147117841077) |
| Release 031 under Wine | The matching archive passed relocation, GUI timer and SQLite on the DC VM with a fresh Wine prefix. |
| Reconstructing the tagged toolchain | The exact compiler archive from SourceForge was verified at SHA-256 `d4a1e6918fd627db03df6b205bd55aa7c8a0e81b4d52578fcff95fcea0f6141f`. Current MSYS2 Perl reports `cygwin`. A staged-only adjustment gets the historical preparation script through patching and generates `buildperl.bat`. The source tag's original bootstrap refers to a missing copy of `Citrus.pm`. The staged build uses the copy already checked into `templates/citrus/lib`, whose contents match release 031's template after line-ending normalization. [First native attempt](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47953105084/job/147096058439) · [Prepared historical source](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47953648327/job/147097926450) |
| Modern inputs | Both upstream Perl tarballs and the exact same MinGW-w64 UCRT 14.2.0 toolchain are pinned. Both use the two upstream fixes for CVE-2026-15534. Both patch sequences were applied to clean sources before the native builds started. Since Perl 5.38 always uses safe environment updates, the embedded launcher now limits its legacy environment switch to older Perl versions. [Profile](https://github.com/oodler577/Citrus-Perl-2/blob/modernize/perl-build-profiles/build/windows-x64.json) |
| Historical native source rebuild | The adapted tag built Perl 5.24.1 with the period compiler from the prepared source. Its upstream test target ran 2,416 files and 823,405 tests. It reported failures in the STDIN terminal check, two Time::Local assertions and the Net::Ping second-port check. The historical batch file stops before installation on test failure. [Native rebuild job](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47954087001/job/147099453297) |
| Perl 5.42.3 on native Windows Server 2022 | Upstream Perl built, installed and reported `MSWin32-x64-multi-thread`. Its core suite passed 2,919 test files and 1,349,075 tests with the upstream noninteractive target. [Windows Perl 5.42.3 core job](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47952338713/job/147093464589) |
| Perl 5.44.0 on native Windows Server 2022 | Upstream Perl built, installed and reported `MSWin32-x64-multi-thread`. Its core suite passed 2,945 test files and 1,390,083 tests with the upstream noninteractive target. [Windows Perl 5.44.0 core job](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47952338713/job/147093464531) |
| Modern launcher templates | The DC VM's Wine build compiled and linked fresh x64 `citrusexec.exe` and `cpwinhelper.exe` with Perl 5.44.0 headers and `libperl544.a`. After embedding a console probe with the recovered launcher generator, Wine executed it with Perl v5.44.0 and reported `MSWin32-x64-multi-thread`. Wine also ran the relocated core and embedded probe from a directory containing a space, with the original installation unavailable. Execution with a full modern Citrus application archive still needs validation. [Launcher changes](https://github.com/oodler577/Citrus-Perl-2/commit/fd615e5) |
| Modern database bindings | Under Wine, DBI 1.656 passed 216 files and 8,650 tests with the Windows 5.44.0 interpreter. DBD::SQLite 1.78 built against that DBI and passed a file-backed smoke check that reopened the database and read back its saved row. The full DBD::SQLite suite under Wine reported 16 failures in `t/33_non_latin_path.t` and did not install the module. Both native Windows builds passed the full DBD::SQLite suite, including the non-Latin path test. |
| Modern Windows validation | On Windows Server 2022, both profiles built the Citrus launchers, passed the native module tests and ran the Wx GUI timer and SQLite smoke test before and after moving the install tree to a directory with a space. [Perl 5.42.3](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47959484352/job/147117920537) · [Perl 5.44.0](https://github.com/oodler577/Citrus-Perl-2/actions/runs/47959484352/job/147117920510). A full modern Citrus Utilities archive and Windows 10 and 11 desktop acceptance remain pending. |
