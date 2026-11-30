# DoomScroller

**Version 0.5P — beta, in development**

DoomScroller is a local webcam app that lets you scroll with eyebrow gestures. Raising both eyebrows scrolls forward; raising one eyebrow scrolls backward. The gesture timing and expression checks are designed to distinguish deliberate scrolling from brief facial movements and ordinary expressions.

In the developer's testing, the gesture recognition has reached over 90% accuracy. Results can vary with camera placement, lighting, and individual movement, so DoomScroller is not guaranteed to work equally well for everyone. The project is in beta, and suggestions or specific design changes that could make it work better for different people are welcome.

## Demo

Try the demo at [motrynstudios.com/DoomScroller](https://motrynstudios.com/DoomScroller). Visit [motrynstudios.com](https://motrynstudios.com) for the website.

## Setup

Use Python 3.10 or newer. From the project folder in PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python DoomScroller.py
```

The app opens the default camera and a resizable preview window. Keep the intended browser or app active because scroll actions go to the currently focused window. Press `Q` to quit. Press `C` to recalibrate; press the apostrophe key to toggle automatic recalibration; press backslash to set a manual threshold; press comma to hide or show overlay details.

## Privacy and safety

Camera frames are processed locally by OpenCV and MediaPipe Face Mesh. The app does not include a camera upload or recording feature. PyAutoGUI sends scroll actions to the active window; moving the mouse to a screen corner will not stop the app because PyAutoGUI's corner fail-safe is disabled. Press `Q` to stop the app when you are finished.

DoomScroller is a beta project and is not guaranteed to be suitable for everyone. It is not a medical device. Please try it in a safe window first and share suggestions or accessibility-related changes that could help it work better for your needs.

See [Privacy](PRIVACY.md), [Terms of Use](TERMS_OF_USE.md), [Third-Party Notices](THIRD_PARTY_NOTICES.md), and [Security](SECURITY.md). Contributions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). The project is available under the [MIT License](LICENSE). Retain the copyright and license notice when redistributing.

## Roadmap

Planned areas of development include:

- Improved facial and emotional tracking.
- A DoomScroller desktop application with visual controls and usage statistics.
- Hand gesture support.
- Mouth gesture support.
- Speech support.
- More improvements based on community feedback.

The roadmap is subject to change as the project develops.

## Contact

For issues and bug reports, the main ways to reach us are [GitHub Issues](https://github.com/MotrynStudios/DoomScroller/issues) or [support@motrynstudios.com](mailto:support@motrynstudios.com).

For general inquiries, hiring, suggestions, or collaboration, email [contact@motrynstudios.com](mailto:contact@motrynstudios.com) or [DM me on Discord](https://discord.com/users/543177724450308136). DMs are open. Please do not send passwords or private camera recordings.

