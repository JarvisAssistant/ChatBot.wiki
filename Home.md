# Jarvis' Intent Parser

### General
This is Jarvis' brain - how he recognizes intent. This is separate from the voice recognition, dealing commands, responding, or anything else. This is simply to recognize intent - the translation from natural language to machine language.

### Examples of what I want Jarvis to be able to do
- Play music (off Spotify or Youtube)
- Turn on/off my lights
- Greet me when he hears me enter my condo/apartment
- Recognize questions that should be Googled
- Mute Jarvis responds so he just does what I command without feedback
- Allow Jarvis to learn new commands on the fly (possibly intelligently, so similar commands are interpreted similarly)
- Allow changing of main Jarvis settings on the fly
- Allow for no-talking mode, say, allowing for claps instead of "turn of lights".
- Allow Jarvis to learn different clapping patterns for different sounds
- Get Jarvis to lock/unlock my door.
- Get Jarvis to repeat after me.
- Get Jarvis to be able to learn other peoples' voices on the fly, or remove them on the fly.
- Get Jarvis to make me a drink.
- Allow Jarvis to learn commands easily.
- Allow Jarvis to tell jokes.
- Allow Jarvis to play videos off Youtube.
- Allow Jarvis to understand multiple commands off one sentence.
- If I say, "Hey Jarvis" I'd like him to wait for a second, then respond with something like "Do you need anything Mr. Duran?", and then allow me to ask something without saying "Jarvis" or "Hey Jarvis". If I don't say anything, he can either stay quiet or respond with something like "Let me know, if you need anything".

Of course, this is a long list of uncategorized things I want Jarvis to be able to do for me. The next step is categorizing them and finding a way to create a syntax tree that encompasses all these intents.

Some of the above notes may not pertain to the intent parser, and may only pertain to the voice recognition, or the command executor, or whatever. However, since this is the main portion of Jarvis, the hardest part to write basically and the component that everything is dependant on, I need to make sure I get this right and try to include everything I want Jarvis to do here.

### Categorization
So really, Jarvis is only going to be getting "commands" or "questions" - those _should_ be the only roots, everything is either a command or a question. If I say a statement, as in something like, "Hey Jarvis, the earth is round", Jarvis should either not respond or say something like "That's interesting Mr. Duran".

So I'm going to use four roots: Command, Question, Statement, Greeting.  
Command - I want Jarvis to do something for me  
Question - I want Jarvis to answer something for me  
Statement - I want Jarvis to do nothing or (maybe) acknowledge it.  
Greeting - I want Jarvis to greet me back.  

#### Commands
TODO

#### Question
TODO

#### Statement
TODO

#### Greeting
TODO