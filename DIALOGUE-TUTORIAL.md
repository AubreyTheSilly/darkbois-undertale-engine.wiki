i have made the dialogue system as accurate to OG Undertale as possible!!!!!!!!! meaning it will follow all the same rules (except wait times. that's slightly different)

# NPC DIALOGUE
this is for things like NPCs. in the properties there will be a dialogue variable. this is an array of strings!!!!!! just add the dialogue you wish to have!!!!!!!! there are also other variables like post interact dialogue, which is the same but it will play after the npc has been talked to (make sure your npc has a unique id!)

# EDITOR DIALOGUE
call DialogueHandler.doDialogue using the parameters below! use the await keyword before it if you want to do different dialogue things in order.
****_NOTE: if you have a cutscene and have a string of dialogue boxes with wait times between them, make sure to set global.can_player_move to false after each dialogue box!_**** ****_NOTE 2: this does not apply to the UTNM variation of the engine!_****

# PARAMETERS
in order:
- dialogue - array - this is an Array[String] aka an array of strings! other types in the array will not work.
- voice - string - the voice variable is used by loading "res://assets/sounds/[voice].wav" so check ur files! default: "SND_TXT1"
- wait_time - float - the time between typing in seconds. default: 0.05
- top - boolean - this is whether the dialogue box appears at the top or bottom. default: false

# DIALOGUE COMMANDS
this is the confusing stuff.
- ^[num] - waits for num/10 seconds. e.g. ^5 = 0.5 seconds
- & - new line. you can also use \n but this exists to stay accurate to Undertale
- %[face]% - changes the dialogue sprite to face. e.g. %floweynice%. Make sure your dialogue animation is added to DialogueHandler's AnimatedSprite2D. (file located in res://objects/dialogue.tscn) In battle, this can run commands. In the enemy object script, add a case statement to the function _spritechange to do so
****_FOLLOWING COMMANDS ARE UTNM ONLY._****
- ~[voice]~ - sets current voice to voice.wav. e.g. ~snd_txtsans~ = voice set to snd_txtsans.wav
- #[htmlcolor] - sets text color to the html color provided. e.g. #ff0000 = red