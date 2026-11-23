Download Pointer from [GitHub Releases](https://github.com/experdot/pointer/releases/latest). Expand **Assets** and choose the package for your computer.

| System | Package | Install |
| --- | --- | --- |
| Windows x64 | `pointer-<version>-setup.exe` | Run the installer and open Pointer from the Start menu. |
| macOS | `pointer-<version>-mac-<arch>.dmg` or `.zip` | Choose `arm64` for Apple Silicon or `x64` for Intel. Open the disk image or extract the ZIP and move Pointer to Applications. |
| Linux x64 | `pointer-<version>-linux-x86_64.AppImage` or `pointer-<version>-linux-amd64.deb` | Make the AppImage executable and run it, or install the DEB on a compatible distribution with your package manager. |

The macOS packages for the version shown in this guide are unsigned, non-notarized test builds. Gatekeeper may block launch. Download and install later macOS test builds manually.

## Open the default workspace

On first launch, Pointer opens a **Welcome** tab and creates a default local account and workspace. Use that workspace for the Old Town exercise. You can create folders in it and open another workspace later. [Working with accounts and workspaces](https://github.com/experdot/pointer/wiki/Workspaces-and-Folders)

Use **Settings → General → Interface language** to choose **English** or follow the system language. The same tab has **Font size** with Small, Medium, and Large. Open **Settings → About** to check the app version against the release you downloaded.

## Prepare a model connection

Have the base URL, API key, and exact model name for an OpenAI-compatible Chat Completions service. Pointer uses this connection for answers and for features such as generated titles. The tutorial names the example connection **Demo model** so you can recognize it in screenshots.

**Next** [Connect a model and send your first message](https://github.com/experdot/pointer/wiki/First-Conversation)
