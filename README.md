# Direct-X-Runtime-DLL-Extractor
A Windows batch script that extracts the .dll files from Microsoft's DirectX End-User Runtime (June 2010) and packages them into a .zip file, **without installing DirectX**.

# Why to Use This?
Usually, the Direct-X-Runtime installer asks for admin permission to install, which if you don't have access to, you can use this workaround to make programs that require Direct-X-Runtime work.

# Requirements
- Windows 10 (build 17063 or newer) or Windows 11

# How to Use
1. Run `Direct-X-Runtime-DLL-Extractor.bat`. It automatically downloads the installer from Microsoft, extracts the .dll files, and packages them into `DirectX_Runtime_DLLs.zip` (with `x86` and `x64` folders).
2. Optionally, enter a game folder when prompted and the script copies the DLLs there for you.

If the installer doesn't download automatically, [download it manually](https://www.microsoft.com/en-us/download/details.aspx?id=8109) and put `directx_Jun2010_redist.exe` in the same folder as the script.

# Using the DLLs in a Game
- Copy only the DLL the error message names (e.g. `d3dx9_43.dll`) into the same folder as the game's main `.exe`.
- Use `x86` for 32-bit games and `x64` for 64-bit games.
- Don't put them in `System32` or `SysWOW64`.

# Troubleshooting
| Problem | Fix |
| --- | --- |
| Download fails | [Download the installer manually](https://www.microsoft.com/en-us/download/details.aspx?id=8109) and place it in the same folder as the script. |
| `tar failed` | Your Windows is too old for built-in `tar`; zip the extracted DLLs manually. |

# Disclaimer
The DLLs belong to Microsoft and are extracted from Microsoft's own installer. This project is not affiliated with Microsoft and is provided as-is.
**This program was also vibecoded, so it might be a bit unstable.**

# License
Released under the [MIT License](LICENSE).

# Extra Note
This program was developed with Claude Sonnet 5.5.
