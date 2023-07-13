<h2 align="center">Welcome to the custoblocks-voice-assistant wiki!</h2>

If you are unfamilear with the word <b>"voice assistant,"</b> or dont't even know what this repository is, read our [README.md](https://github.com/abraha2/RPI-voice-assistant/blob/main/README.md) file.<br>

<b>Let's see...</b><br>
You just downloaded your very own copy of custoblocks-voice-assistant, and now, you want to jump right in!

### Step 1, calling your assistant
<p>
 Voice assistants all have something in common with each other, the <b>hotword</b>.<br>
A hotword is something you say to make your voice assistant start listening to you.<br>
For example, "Hey Google," "Alexa," or "Hey Siri," are hotwords from the three most popular voice assistants, today.<br>
The default hotword for custoblocks is "system command."<br>
However, you can change it in the 
<a href="https://github.com/abraha2/RPI-voice-assistant/blob/main/main.py"> main.py</a>
file, if you want.<br>
So, to make custoblocks listen to you, you have to get it's attention by saying it's <b>hotword</b>
</p>

### Step 2, giving commands
<p>
  So, you have it's attention, (You've gotten so far!) but what now?
Let's issue our <b>first command</b>.<br>

Let's take a look at the built-in (default) commands that custoblocks already has, fresh out of the box.

1. [Wikipedia access](#wikipedia-access)
2. [YouTube playback](YouTube-playback)
3. Reading the time of day
4. Jokes
5. Local media playback
6. Basic math
7. Self-termination
8. System shutdown/reboot

#### Wikipedia access
#### YouTube playback
#### Reading the time of day
#### Jokes
#### Local media playback
#### Basic math
#### Self-termination
#### System shutdown/reboot

### Step 3, making your own commands.
Unlike Google, Amazon, and Apple, we don't have any access to powerful language recognition software.<br>
This means that you can't just tell a fresh download of custoblocks to play your favorite music. (No, that would be too easy!)<br>
Instead, each command has to be <b><i>hand-coded</i></b> in a special format called an <b>elif block</b>.