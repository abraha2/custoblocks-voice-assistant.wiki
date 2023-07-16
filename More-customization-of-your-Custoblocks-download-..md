<h1>More customization!</h1>
<p>
Now that we've finished setting up the media player, we can move on to the real magic.
</p>

<h2>Building your <b><b>own</i></b> commands
<p>
We're finally here!<br>
One of the coolest things about Custoblocks is that you can make your own commands!<br>
Let's get right to it.
</p>

<h3>preperation/explanation</h3>

Another thing in the Custoblocks repository is the file `main.py`.<br>
<i>Random fact:</i> You can rename this file as anything, and it won't break the program!<br>
Try renaming it to your assistant's hotword.  I think you'll like that.<br>

Anyway, I want you to open that file in thonny, just like we did with `media_archive.py`<br>
Inside, you should see a bunch of code. It might be complicated, but we'll walk you through it.<br>
Navigate through the file, until you see a cluster of lines, beginning with `if`,`elif`, or `for`.<br>
We'll focus on these lines for a while.<br>
See how the code is grouped together into 'paragraphs' (or blocks) of code?<br>
Furthermore, do you see how each block begins with one of the following:<br>
`if`,`elif`, or `for`, and ends with `return`?<br>
Of course, you can see more `if`, `elif`, and `for` statements, nested inside of these blocks.<br>
However, those do not mark the start of new blocks. Instead, they merely<br>
reside inside, and are part of, the main blocks of code.

Now that you recognise the beginning, end, and overall structure of each command's code block,<br>
I will show you, in general, what a command block should do.<br>

In short, each block says this:<br>

`if [some random keyword(s)] is found in the voice input`<br>
`# delete those keywords from the voice input`<br>
`process the remaining text (from the voice input)`<br>
`return the result.`<br>
The line beginning with `#` is only here, if the computer<br>
doesn't need the detected keyword(s), while processing it's response.

Once you understand all this, making new commands becomes very easy!<br>
Ok, not that easy, you still have to know enough Python code.<br>
However, we will guide you through some basics

- The `text` variable stores the text generated from the voice input<br>
- Keep each block short
  - If you need a lot of code for the block, just write a little code, and import the rest.
- `elif` can only begin the block if the previous block begins with `if`, or `elif`

That's all the basics we can cover, without launching into a full-blown Python class.

Like we said before, even though we taught you some basics, you'll <i>still</i> need<br>
some Python knowledge/experience, in order to write a command block.
This is <i>not</i> a python class, it's a software wiki.

***

<h3>Turn your imagination loose!</h3>

Now that we've walked you throug a lot about how to customize your Custoblocks<br>
download, it's up to you, to do the rest.<br>
So go program your your dream command, or (if you don't know how)
hit the books, and [learn some python!](https://www.learnpython.org)


<!--
<i>Sorry, this is where the wiki stops for now.<br>
There's more to come later</i><br>

<i>"We have unfinished buisness." -(the devs)</i>
-->