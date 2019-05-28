The ChatBot defines the intent recognition for Jarvis and nothing else using the Rasa NLU.

By default, Jarvis will have default intent recognition, but for the most part, Jarvis should be able to learn really easily - that's the goal.

### Default commands
- Search something on google/bing/duckduckgo and give me the first response
- Get the weather
- Get the time
- Set reminders and alarms for relative times and absolute times, recurring or non-recurring.
- Mute/No feedback
- Define command

### Custom Commands
This should allow me to easily create new custom commands without having to touch the code.

#### Examples

Map a single action to a command.
```
Jarvis, define a new action called "lock the door"
- Yes sir. How do I "lock the door"?
It's an action on my phone.
- Whenever you're ready.
*tap the button corresponding to lock the door*
- Okay, got it. Anything else?
No, thanks.
```

Map physical objects to Jarvis
```
Jarvis, I'm defining a new object called a door.
- Yes sir. I am now aware of a "door". What can it do?
A door has a state that is either locked or unlocked.
- Okay, show me what's "locked" and what's "unlocked".
*Does the action on the phone*
- Is there anything else a "door" can do?
No, that's all.
- As you wish.
```

More complex physical objects
```
Jarvis, I'm defining a new object called a light.
- Yes sir. I am now aware of a "light". What can it do?
A light has a brightness that is between 0 and 100.
- Is there anything else a "light" can do?
Yes, a light can be toggled on or off.
- Okay, show me what's "on" and what's "off".
*Does the mapping on the phone*
- Got it. Is there anything else a "light" can do?
No, that's all, thanks.
- My pleasure.
```

Defining groups
```
Hey Jarvis, I'm going to categorize my lights.
- Okay, whenever you're ready.
These are living room lights.
- Show me the living room lights.
*Taps the living room lights on phone*
- Got it. Any more?
These are the bedroom lights.
- Show me the bedroom lights.
*Taps the bedroom lights*
- Okay. Anything else?
No, that's fine.
- Glad to be of service, Mr. Duran
```


