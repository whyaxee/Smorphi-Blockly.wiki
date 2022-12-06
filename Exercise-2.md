## Items needed:
* An assembled Smorphi mini / Smorphi <sup> 2</sup> robot
* A computer
* A USB to USB-c cable
* Internet connection

## Objectives of exercise:
1. Download and set up SmorphiBlockly
2. Learn how to use SmorphiBlockly

<br />

Steps | Description
-- | --
1 | [Download SmorphiBlockly] <br><br /> Go to https://github.com/roarLab/Smorphi-Blockly to download the latest version of our files via the download zip button. It can be found in the drop down after clicking on the green Code button. Make sure you downloading from the Main Branch. <br /> <br /> SmorphiBlocky is a visual graphical programming editor for Smorphi robots. It  Provide static type language blocks and code generators for programming on Smorphi robots. Features of SmorphiBlockly consist: <li>Programming Smorphi using drag and drop code blocks. <li>Uploads the code using Arduino IDE to Smorphi Master board <li>Useful "code block warnings". <li>Compatible with any Smorphi robots, Arduino and ESP32 related boards. <li>Works on Windows / Linux. <br></br>
2 | [Setup SmorphiBlocky] <br><br /> Unzip the downloaded zip file. In the Smorphi-Blockly-main folder, click on <u>arduexec->server->start</u> <br><br>After clicking on <u>start</u>, a website will open. This will be where you will work with SmorphiBlocky.<br /><br />
3 | [Smorphi libraries] <br><br /> On the interface, you can see the first 4 tabs mentioning Smorphi. This 4 tabs contain code that you can use regarding Smorphi. <br></br> The rest are common code that you can use generally.<br /><br />
4 | [How to use SmorphiBlockly] <br><br /> If you take a closer look, you will see that these code blocks look like puzzles pieces. You can think of building your code like matching puzzles.<br /><br /> INSERT IMAGE <br /><br /> Some code blocks have missing piece in them, so you will have to fill in the missing code block.<br /><br />
5 | [Test your setup] <br><br />Connect your computer to the board and select the port. Key in the below code into your IDE.<br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/2/2.12.png)<br /><br /> Your Smorphi should move forward for 3 seconds, stop for 3 seconds and then repeat. <br /><br /> NOTE: Usually, when you upload the code to the master board, the process should complete automatically. However, sometimes the upload will be stuck at ‘connecting……’ <br /><br />![](https://github.com/WefaaRobotics/Smorphi-Wiki/blob/main/Robot%20exercises%20images/2/2.13.png)<br /><br /> There are 2 solutions for this. <ol><li>Before it resolves into an error, press and hold the Boot button and click the enable button on the Master board at the same time, then release and wait. The code should complete the upload to the master board. </li><li>You can unplug and reconnect the USB cable from the Master board to your computer and then reupload the code.</li></ol> <br /><br />