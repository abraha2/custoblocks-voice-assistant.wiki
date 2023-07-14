<h2 align="center">Welcome to the custoblocks-voice-assistant wiki!</h2>
<p>
If you are unfamilear with the word <b>"voice assistant,"</b> or dont't even know what this repository is, read our <a href="https://github.com/abraha2/custoblocks-voice-assistant/blob/main/README.md"> README.md</a>
 file.<br>
</p>
<p>
<b>Let's see...</b><br>
You just downloaded your very own copy of custoblocks-voice-assistant, and now, you want to jump right in!
</p>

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
Say into your microphone, "System command, what time is it?"

If all went well, you should hear a computerized voice tell you the time, through your computer's speakers.
</p>
<p>
Let's take a look at the built-in (default) commands that custoblocks already has, fresh out of the box.<br>
</p>

1. [Wikipedia access](#wikipedia-access)
2. [YouTube playback](#youtube-playback)
3. [Fetching the time of day](#fetching-the-time-of-day)
4. [Jokes](#jokes)
5. [Local media playback](#local-media-playback)
6. [Basic math calculator](#basic-math-calculator)
7. [Termination module](#termination-module)

***

#### Wikipedia access
<p>
What is spam, just what is it??<br>
Well, <b>ask your voice assistant!</b><br>
Custoblocks has a Wikipedia look-up function, so you can ask it questions about topics already covered on Wikipedia.<br>

<i>Here's the syntax</i><br>
`[hotword], what is "x?"` <br>
`[hotword], who is michal jackson?` 

`Please Note`<br>
Right now, the only things Custoblocks can look up on Wikipedia, are things that answer the questions "Who is," and "What is." That is, unless you want to ask your voice assistant "Who is the empire state building"!
</p>

***

#### YouTube playback
<p>
Custoblocks can also play videos/music from YouTube.<br>
Once you say the voice command, the requested media is opened up in a new tab in your default browser.

<i>Here's the syntax</i><br>
`[hotword], play on youtube [some random media]`<br>

`Please Note`<br>
This function is a bit sketchy, due to the fact that it doesn't always work.<br>
We dont't have a clue as to why!
</p>

***

#### Fetching the time of day
<p>
Tired of never knowing how much time you've wasted on your computer?<br>
No prob, buddy. We got you covered!<br>
You can simply ask your voice assistant what time it is, and you'll get a detailed report.

<i> Here's the syntax</i><br>
`[hotword], [any sentence with the word 'time' in it.]`

The reason this works is because Custoblocks only listens for the word "time."<br>
If you said `[hotword] spam spam spam time spam eggs and spam` it would tell you the time,<br>
without knowing a single difference!
</p>

***

#### Jokes
<p>
Hey, guess what? We've automated bad dad jokes!<br>
Custoblocks can tell you a joke, anytime you ask. Good luck understanding it, though!<br>
(The speech engine isn't very good. We're looking for ways to fix it, though.)

<i>Here's the syntax</i><br>
`[hotword] [any sentence with the word 'joke' in it.]<br>

(same reason as in the time module.)
</p>

***

#### Local media playback
<p>
Imagine you downloaded some music from the web.<br>
With Custoblock's <b>built-in media player</b>, all you have to do is<br>
say the word, and it will play the whatever audio/video you want, automatically.<br>

This command is a tad more complicated. So much so, that we've split it into two sections<br>
For now, we'll just show you how to use it.

<i>Here's the syntax</i><br>
`[hotword] play media [media]`<br>
`[hotword] pause media`<br>
`[hotword] stop/resume playback`<br>
`[hotword] set volume [percentage]`

`Please Note`<br>
There <i>is</i> a difference between `play media`, and `resume playback`,<br>
as well as a difference between `pause media`, and `stop playback`.<br>
We'll teach you how to use each one, in turn.

`play media` is for "loading" new media files into the player, and playing them.<br>
`resume playback` is for <i>un-pausing</i> previously paused media.<br>
So, if you use `play media` to un-pause the player, it will try to load new<br>
media into the player and play it, even though you never specified what to play.<br>

Here's the difference between `pause media`, and `stop playback`.<br>
`pause media` will temporarily halt the playback of the specific media file you are playing,<br>
until you un-pause it with the `resume playback` command. Then, it will start playing the<br>
media file again, right where you left off. (unless you reboot your Raspberry Pi, of course.)<br>
`stop playback` will completely halt playback, and will not remember where you left off,<br>
even if you use `resume playback`. You could think of it as a sort of shutdown<br>
command for the player. Using it will deactivate the player, freeing up valuable system resources.<br>

`set volume` sets the player's volume.<br>
This one is tricky.

`[hotword] set volume [volume]`

Instead of saying `system command, set volume 40`, you have to say<br>
`system command, set volume four zero.`<br>
It has to do with how we made the text to number conversion system.<br>
Instead of you saying, let's say, "four-thousand," you would have to say "four zero zero zero,"<br>
in order to have Custoblocks recognize it as a number.

`Please Note`<br>
In order to use the local media player, you first have to show it where all your media is,<br>
and what you call each file.<br>
This will be covered, later on, in the wiki
</p>

***

#### Basic math calculator
<p>
Oh, no! Your calculator is out of batteries!<br>
Your phone is, as well!<br>
Whatever will you do?!<br>
Don't sweat it, though. Custoblocks has a basic math calculator, just for those desperate moments.<br>

<i>Here's the syntax</i><br>
`add/subtract/multiply/divide [number 1] and [number 2]`

`Please Note`
It's a bit tricky to tell which number to put first, when issuing a math-related command.<br>
In fact, even <b>we</b> forgot!<br>
</p>

***


#### Termination module
<p>
This command set allows you to do three key tasks.<br>
each task is reffered to, as an 'exit level,' because each command exits from something

<i>Here's the syntax</i><br>
`[hotword] abort process, exit level [1-3]`

As we just said, there are three levels of execution, in this command<br>

- Level 1
  - quit Custoblocks
- Level 2
  - reboot your Raspberry Pi
- Level 3
  - Shutdown your Raspberry Pi

To do any one of these three tasks (let's say you want to do the second one), you would say this:<br>
`[hotword] abort process, exit level 2`<br>
Don't say it now, though, or you won't get to finish this awesome wiki! 
</p>

***

### Congradulations!
<p>
Now, you can operate Custoblocks, your very own, open-source,<br>
customisable voice assistant.<br>
Go test it out, build a hands-free kareoke machine, or a calculator with no buttons!<br>
Let your kids have fun spitting random nonsense commands into the microphone.<br>
(You <b><i>know</i></b> they will)<br>
Last, but not least, make that thing fully <i>yours</i>.<br>
Customise the heck out of it, with our upcoming tutorial.
</p>

<!--
<i>Sorry, this is where the wiki stops for now.<br>
There's more to come later</i><br>

<i>"We have unfinished buisness." -(the devs)</i>

### Step 3, making your own commands. (or "putting the <b>custom</b> in Custoblocks!")
(Have this on a seperate page.)
Unlike Google, Amazon, and Apple, we don't have any access to powerful language recognition software.<br>
This means that you can't just tell a fresh download of Custoblocks to play your favorite music. (No, that would be too easy!)<br>
Instead, each command has to be <b><i>hand-coded</i></b> in a special format called an <b>elif block</b>.
-->