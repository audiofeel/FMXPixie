# FMXInput — vendored Windows subset

FMXPixie vendors only these two units from [HemulGM/FMXInput](https://github.com/HemulGM/FMXInput):

- `FMXInput.pas`
- `FMXInput.Windows.pas`

The files match the source contents at upstream commit
[`bcb3d5bf3617edc59410904b8780e0e58c9bd093`](https://github.com/HemulGM/FMXInput/commit/bcb3d5bf3617edc59410904b8780e0e58c9bd093),
dated 2026-10-15. The repository's BOM and line-ending representation may differ.
The Linux, macOS, Android, and iOS backend units from upstream are not vendored;
FMXPixie's project is configured for Win32 and Win64.

The FMXPixie wrapper is `ThirdParty/FMXPixie.Input.pas`. It polls the backend
through an FMX timer. Create, poll, stop, and shut down the service on the main
UI thread. Stop polling and call `FInput.Shutdown` before shutting down the
FMXPixie host. Only one Windows Raw Input backend may be active in a process.

The upstream MIT license is retained in [LICENSE](LICENSE).
