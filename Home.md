# RaccoonFacts Easy Twitch View Bot

## Overview
**RaccoonFacts Easy Twitch View Bot** is a Windows Forms application designed for educational purposes to demonstrate automation of Twitch viewership using Selenium WebDriver and external proxy sites. The **V0.0.1-Alpha** release is the first public version, distributed as a ClickOnce installer.

**Note**: This project is for **educational and research purposes only**. Using view bots violates [Twitch's Terms of Service](https://www.twitch.tv/p/en/legal/terms-of-service/) and may result in account bans. Use at your own risk.

## Release Information
- **Version**: V0.0.1-Alpha
- **Release Date**: May 08, 2025
- **Download**: [GitHub Releases](https://github.com/raccoonfacts/RaccoonFacts-Easy-Twitch-View-Bot/releases/tag/V0.0.1-Alpha)
- **License**: MIT License

## System Requirements
- **Operating System**: Windows (7, 8, 10, or 11)
- **.NET Framework**: 4.8 (automatically installed by the ClickOnce installer)
- **Google Chrome**: Required for Selenium WebDriver (ChromeDriver included, but must match your Chrome version)
- **Internet Connection**: Needed for proxy sites and Twitch access

## Installation
1. **Download the Release**:
   - Visit the [V0.0.1-Alpha release](https://github.com/yourusername/RaccoonFacts-Easy-Twitch-View-Bot/releases/tag/V0.0.1-Alpha).
   - Download `RaccoonFactsTwitchBot_V0.0.1-Alpha.zip`.

2. **Extract the ZIP**:
   - Unzip the file to a folder on your computer.

3. **Run the Installer**:
   - Double-click `setup.exe` in the extracted folder.
   - Follow the prompts to install. The installer will:
     - Install .NET Framework 4.8 if not present.
     - Add the application to your Start Menu.

4. **Handle ChromeDriver**:
   - The installer includes `chromedriver.exe`, but it must match your Google Chrome version.
   - If a version mismatch error occurs:
     - Download the correct ChromeDriver from [chromedriver.chromium.org](https://chromedriver.chromium.org/downloads).
     - Replace `chromedriver.exe` in the application folder (e.g., `C:\Users\YourUsername\AppData\Local\Apps\2.0\...`).

## Usage
1. **Launch the Application**:
   - Open the Start Menu and find `RaccoonFacts Easy Twitch View Bot` 
   - Double-click to start.

2. **Configure the Bot**:
   - **Twitch Channel Name**: Enter the target Twitch channel’s username.
   - **Bot Count**: Set the number of viewer bots to simulate.
   - **Interval**: Specify the time interval between bot actions (in seconds).
   - Click **Start** to begin automation.

3. **Stop the Bot**:
   - Click **Stop** to halt the bot’s activity.

## Included Files
- `setup.exe`: ClickOnce installer for the application.
- `RaccoonFacts_Easy_Twitch_View_Bot.application`: ClickOnce manifest.
- `Application Files`: Contains the executable, Selenium DLLs, `chromedriver.exe`, and `LICENSE.txt`.
- `LICENSE.txt`: MIT License.

## Known Issues
- **Alpha Status**: This early release may contain bugs or incomplete features.
- **ChromeDriver Mismatch**: Manual update of `chromedriver.exe` may be needed.
- **Proxy Reliability**: External proxy sites may be unstable or blocked.
- **Performance**: High bot counts may slow the application.

Report issues on the [GitHub Issues page](https://github.com/raccoonfacts/RaccoonFacts-Easy-Twitch-View-Bot/issues).

## Contributing
Contributions are welcome! To contribute:
- Fork the repository and submit pull requests.
- Check the [Contributing Guidelines](https://github.com/raccoonfacts/RaccoonFacts-Easy-Twitch-View-Bot/blob/main/CONTRIBUTING.md) (if available).
- Suggest features or report bugs via [Issues](https://github.com/raccoonfacts/RaccoonFacts-Easy-Twitch-View-Bot/issues).

## Disclaimer
This software is provided for **educational purposes only**. The developers are not responsible for misuse or violations of Twitch’s Terms of Service. Use responsibly and respect platform policies.

## Contact
For questions or support, open an issue on the [GitHub repository](https://github.com/raccoonfacts/RaccoonFacts-Easy-Twitch-View-Bot).