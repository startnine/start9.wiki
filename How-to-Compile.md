Process is currently TBD and evolving as we speak. For now though, here's a preliminary guide that works "for now":
- Build Start9_API project
- Set output paths for TestFixedModule and TestTransientModule projects to "%appdata%\Start9\Modules". Note that Visual Studio does not seem to like environment variables, so you'll have to use a relative path.
- Build (and optionally run) the Start9 project