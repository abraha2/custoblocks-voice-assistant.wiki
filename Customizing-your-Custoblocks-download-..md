<h1>Putting the Custom into Custoblocks</h1>

So, we've covered the first two steps, so far.<br>
How to get your assistant's attention, and how to issue it a command.<br>
Now, we will cover the third step:

<h2>Making Custoblocks your own!</h2>
<p>
In this page of the wiki, we will show you how to customize existing commands,<br>
as well as how to make <i><b>custom commands</b></i> for your voice assistant.<br>
</p>

Unlike Google's, Amazon's, and Apple's voice assistants, we don't have any access to<br>
powerful language recognition software. This means that you can't just tell a fresh<br>
download of Custoblocks to play the top 10 greatest hits. (No, that would be too easy!)<br>
Instead, each command has to be <b><i>hand-coded</i></b> in a special format called an<br>
`elif` block. The reason we call them this is that each 'paragraph' (or block)<br>
of code that makes up each command, is usually preceeded by the word `elif`.<br>
However, we don't need this info at the moment, so we'll get back to it, later.

We first need to finish setting up one specific command, before we make our own from scratch.<br>
Yup, that's right. I'm looking at you,
<b>Local media player!</b>

<h3>Setting up the media player</h3>
<p>
We didn't do this step in the previous page.<br>
That's because it technically fell under 'customization,' and not 'setup.'<br>
</p>
By now, you may have noticed two files in the Custoblocks repository.<br>

`vlc_player_lib.py`
and
`media _archive.py`<br>

These are the two Python scripts that make up the local media player.<br>
The first one is for actually playing audio and video, while the second is<br>
for storing the <i>paths</i> to those audio and video files that you want to play,<br>
so that Custoblocks knows where to find them.<br>
We'll be looking at just the second one: `media_archive.py`

Go ahead, don't be shy. Open it up, and take a look at the code inside.<br>
You might want to use <b>Thony</b> for this. You can find it the<br>
programming tab of the start menu, or install from your terminanal<br>
(start menu/accesories/terminal) using `sudo apt install thonny`.<br>
Now that you've opened it, I want you to look at the line of code that says:<br>
`filepath_dict = {"": ""}`<br>
This line of code is the main engine of the whole file.<br>
It's only job is storing the location of the media you tell the media player to play.<br>
All the other code in the file is for reading that one line.

Here, we'll show you how to store your media's <i>filepath</i> in that one line of code.<br>
First, we have to teach you <b>how to use a dictionary</b>.

In python, when you create a variable with curly brackets `{}`<br>
like this: `filepath_dict = {}` it becomes a dictionary.<br>
The dictionary stores information in sets of double quotes. `""`<br>
The set of double quotes before the colon is called the key.<br>
`filepath_dict = {"": ""}`<br>
Let's say that you're looking up the word 'soup' in the dictionary.<br>
The word 'soup' is called a key.<br>
The set of double quotes <i>after</i> the colon is called the definition.<br>
I  think that's pretty self-explanitory.<br>
With all that in mind, her's how to write a <b>dictionary entry</b><br>
`dictionary_entry = {"soup": "A delicious, hot, brothy liquid that is eaten from a bowl"}`

In the same way, you want to take the names of your song files, and put them<br>
into the place where the key is stored, and the song's filepath, into the place<br>
where the definition is stored.

Let's say that you want to put 'Love Story, by Tailor Swift,' into the `filepath_dict` variable,<br>
so that you can play it with a voice command, later.<br>
Here's how you would do it.<br>
`filepath_dict = {"love story": "/home/pi/music/love-story.mp3"}`<br>
Here's how to do it for another song: (Step, Step by Elza Kansaki)<br>
`filepath_dict = {"step step": "/home/pi/Music/step-step.mp3"}`<br>
Each of these is called a <b>dictionary entry</b>

What if you want to put multiple songs (entries) into the dictionary?<br>
That's easy! all you do is put a comma after the second set of quotes.<br>
`filepath_dict = {"": "",}`<br>
Then, with your text cursur <i>just</i> after that comma, you press enter to start a new line.<br>
(You don't HAVE to do that, though. it just looks neater)<br>
After that, you just type out another set of quotes, like this:<br>
`"": ""`<br>
In the end, the variable should look like this:<br>
`filepath_dict = {"": "",`<br>
                 `"": ""}`<br>
or this:<br>
`filepath_dict = {"": "", "": ""}`<br>
It doesn't matter which one it looks like, as long as it looks like one of them.

`Please Note`<br>
It's fine if, when you press enter, the computer auto-moves the<br>
second set of quotes to be under the first one.<br>
Like this:<br>
`"": ""`<br>
`"": ""`<br>
This is just for looks, and doesn't matter at all. 

Once you have at least one dictionary entry programmed into the `media_archive.py`<br>
file, you can start using Custoblocks to play media on your Raspberry Pi, hands-free.<br>
Although, your accesable library will only be as large as the filepaths you've programmed into the dictionary.

***

<!--
(this paragraph is for command creation)
In short, each block says this:<br>

"if [some random keyword(s)] is found in the voice input, then do these things."<br>

Once you understand that, making new commands becomes very easy!<br>
Ok, not that easy, you still have to know enough Python code.<br>
However, we will guide you through some basics.
-->

<i>Sorry, this is where the wiki stops for now.<br>
There's more to come later</i><br>

<i>"We have unfinished buisness." -(the devs)</i>