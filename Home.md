RaccoonFacts Easy Twitch View Bot Wiki

Overview

RaccoonFacts Easy Twitch View Bot is a Windows Forms application designed for educational purposes to demonstrate automation of Twitch viewership using Selenium WebDriver and external proxy sites. The V0.0.1-Alpha release is the first public version, distributed as a ClickOnce installer.

Note: This project is for educational and research purposes only. Using view bots violates Twitch's Terms of Service and may result in account bans. Use at your own risk.

Release Information





Version: V0.0.1-Alpha



Release Date: May 08, 2025



Download: GitHub Releases



License: MIT License

System Requirements





Operating System: Windows (7, 8, 10, or 11)



.NET Framework: 4.8 (automatically installed by the ClickOnce installer)



Google Chrome: Required for Selenium WebDriver (ChromeDriver included, but must match your Chrome version)



Internet Connection: Needed for proxy sites and Twitch access

Installation





Download the Release:





Go to the V0.0.1-Alpha release.



Download RaccoonFactsTwitchBot_V0.0.1-Alpha.zip.



Extract the ZIP:





Unzip the file to a folder on your computer.



Run the Installer:





Double-click setup.exe in the extracted folder.



Follow the prompts to install the application. The installer will:





Install .NET Framework 4.8 if not already present.



Add the application to your Start Menu.



Handle ChromeDriver:





The installer includes chromedriver.exe, but it must match your Google Chrome version.



If you see a version mismatch error:





Download the correct ChromeDriver from chromedriver.chromium.org.



Replace chromedriver.exe in the application folder (e.g., C:\Users\[YourUsername]\AppData\Local\Apps\2.0\...).

Usage





Launch the Application:





Open the Start Menu and find RaccoonFacts Easy Twitch View Bot (under your publisher name, e.g., YourName or RaccoonFactsDev).



Double-click to start.



Configure the Bot:





Twitch Channel Name: Enter the target Twitch channel’s username.



Bot Count: Set the number of viewer bots to simulate.



Interval: Specify the time interval between bot actions (in seconds).



Click Start to begin automation.



Stop the Bot:





Click Stop to halt the bot’s activity.

Included Files





setup.exe: ClickOnce installer for the application.



RaccoonFacts_Easy_Twitch_View_Bot.application: ClickOnce manifest.



Application Files: Contains the executable, Selenium DLLs, chromedriver.exe, README.txt, and LICENSE.txt.



README.txt: Installation and usage instructions.



LICENSE.txt: MIT License.

Known Issues (V0.0.1-Alpha)





Alpha Status: This is an early release and may contain bugs or incomplete features.



ChromeDriver Mismatch: You may need to manually update chromedriver.exe if your Chrome version differs.



Proxy Reliability: External proxy sites may be unstable or blocked.



Performance: High bot counts may slow down the application.

Report issues on the GitHub Issues page.

Contributing

Want to improve the project? Contributions are welcome!





Fork the repository and submit pull requests.



Check the Contributing Guidelines (if available).



Suggest features or report bugs via Issues.

Disclaimer

This software is provided for educational purposes only. The developers are not responsible for any misuse or violations of Twitch’s Terms of Service. Always use responsibly and respect platform policies.

Contact

For questions or support, open an issue on the GitHub repository or contact the maintainer at [your contact info, if applicable].