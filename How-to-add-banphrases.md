# Banphrases: how and what
## The what and all
### Banphrases
In case you don't know banphrases are phrases that aren't allowed to be said in chat.

Whenever someone says one of these phrases the bot will autoban them unless they have a role (RDJ, VIP, etc.). This usually for the case of scam links, spam that kind of stuff.

### The bot
The bot doesn't automatically update it's banned phrases when the update is pushed to the repository. Whenever you have updated it and want it update quickly just message Matt and he'll update the bot for you.

It's case insensitive so don't worry about that.

## The how and stuff
### Step 1: Open the file
Assuming you want to just edit the file in your browser, just go to [banphrases.json](https://github.com/nightbloo/nb3bot/blob/master/banphrases.json) in this repository.

And then press this button: 

![Edit button](http://i.imgur.com/cQLgi0u.png)

Which is located around the top right of the files contents.

### Step 2: Editing the file
This file is a JSON file, a sort of file that's frequently used in programming to store data.

If you want to read up on the syntax yourself here is a good tutorial: [JSON Tutorial](http://www.tutorialspoint.com/json/json_syntax.htm)

And here's an example of how the banphrase file looks and what stuff is what:

**Comments don't exist in JSON all the small comments I make here explaining what is what will not be in the actual file.**

```javascript
{
  "banPhrases": [ // <--- start of the array, you won't need to put anything above this
    {
      "phrase": "Banned phrase", // <--- put your banned phrase here, it's case insensitive
      "reason": "Saying a banned phrase", // <--- whatever reason you want the bot to say after banning
      "banTime": "p" // <--- either time in minutes or 'p' for permanent
    }, // <--- unless it's the last entry it needs a comma inbetween objects (objects are indicated with the curly brackets)
    { // <--- start of object, github will indicate this in the editor when your insertion point is at the end bracket
      "phrase": "Banned phrase 2",
      "reason": "Saying a banned phrase",
      "banTime": 60 // <--- if in minutes don't put it in quotes
    } // <--- end bracket
  ] // <--- end of array, you don't have to put anything below this
}
```

So basically all you need to do is copy:
```json
{
  "phrase": "Banned phrase",
  "reason": "Saying a banned phrase",
  "banTime": "p"
},
```
And edit this to whatever you want it to be, however do make sure that after every object (stuff inside the curly braces) is a comma **except** for the last one.

### Step 3: Saving it
After you've edited it you can just scroll down to where you'll see commit message, the title to it and a description. The title automatically has "Update banphrases.json" which is fine (please just leave it at that). However please do add a description saying what all you added and maybe a why as well.

After that just click the commit changes button and you're done :+1:.