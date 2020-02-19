The TextMate bundle for FileMaker provides a _Tidy_ command. But sometimes it's not worth the round trip to TextMate if your interaction with the calculation is minimal. That's what the _FileMaker: Format Calc_ service is for. Just select your text, run the service from your contextual menu, and there you go – your calculation is formatted!

The download also contains a plain script that you can run any way of your choosing (scripts menu, Quicksilver, dock, etc). Just copy your text, run the script and paste.

[Format_Calc.zip](https://www.dropbox.com/s/q55jv4vwopgroed/Format_Calc.zip?dl=1)

### Installation Instructions

Download and unzip the package above. Simply copy the _FileMaker/ Format Calc_ file into the following directory. (Create the folder if needed.)

`~/Library/Services`

### FAQ

**Is there a way to customize the formatting?**

Yes, but only if you hack the file. (Hint: Open the package contents of the service and edit the tidy.pl file.) I hope to provide better support for preferences in the future.

**Why isn't the service enabled when I'm in FileMaker's calculation dialog?**

In other words, the services are grayed out under your Apple () menu. I don't know why. But you can call your service via the contextual menu (i.e., right-clicking)