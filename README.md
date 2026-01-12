 prompt
	jump teste/
- dialog
	jump timeline/
- seguir
[background arg="res://anime_skybox.jpg" fade="0.0"]
unknown: are you awake?
join helsiebot left
unknown: Damn you're out cold
- where am i?
	unknown: you're in a hospital room,  [br]recovering from whatever happened to you
- how long i've been out?
	unknown: i think 2 days since we brought you here
	[wait time="0.7"]
unknown: but how do you feel?
- good,i think
	unknown: glad to hear it
	set {points} += 10
- i've got a little headche
	unknown: really? but your signs seems normal
- why are you here with me?
	unknown: well...since i found you, im looking out for ya
unknown: by the way my name is  [color=#FF0000]Helsie[/color]
[color=#FF0000]Helsie[/color] [br]seems like a prestige student
label stop
helsiebot: so you have a name or?
- My name is...
	[text_input var="player_score"]
- dont recall
	by selecting this option you will be selecting a default name[br]do you wish to proceed?
	- no
		jump stop
	- yes
		set {player_score} = "ryan"
helsiebot: huh {player_score} what a weird name
- what happened to me?
	helsiebot (helsie_sad): *sigh*...we dont know it yet
- what im doing here?
	helsiebot: we are making sure that you're okay
	[wait time="1.0" hide_text="false"]
	helsiebot: ... there's no need to fear
helsiebot (helsie_talk): we found you in the [color=#FF0000]woods[/color]...if that can help
helsiebot: but besides that we no nothing about happening to you
helsiebot: or what you're doing there
[wait time="1.0" hide_text="false"]
helsiebot: you know anything about what happened?
helsiebot: any small detail would help
- i cant remember
- my mind is foggy...
	helsiebot: ...i suppose that makes sense
helsiebot: ok i let you rest for now,i'll be in the other room if you need me...
leave helsiebot
label room
[background arg="res://anime_skybox.jpg" fade="0.0"]
what should i do now?
- check your belongings
	a shirt with the tag  "{player_score}"...
	i dont remember here it came from
	...there's nothing more of importance
	jump main/room
- go to the rest room
	jump restroom/
- Talk to Helsie
	jump helsievents/
- open the door
	there's a weird looking door in the corner
	should i open it?
	- no
		jump room
	- yes
		jump main/continue
label continue
[background arg="res://anime_skybox.jpg" fade="0.0"]
*opening door sound*
[wait time="1.0"]
you see some files on the table...
i feel uneasy about it... [br]
label panel
- check the photo on the right
	a hideous monster...
	[wait time="0.2"]
	the file reads\:[br]"monster in a black mask ,dangerous foe that waits the best opportunity to attack...
	...pacient and knows our tricks also very powerful thunder powers[br]be sure to not encounter it alone[br]be extra careful..."
	the file ends here
	jump panel
- check the photo on the left
	the file reads\: [br] "fierce monster,that engages at first sight...
	very powerful attacks with a heavy armor [br] but predictable movements,make sure to [color=#FF0000]expose his weak point[/color] to strike..."
	jump panel
- check the folder
	a folder with a photo half exposed...
	it seems familiar...somehow
	should i check it out?
	- no
		jump panel
	- yes
		[wait time="0.4"]
		unknown: ...you shouldnt be here...
a feminine voice appears behind me
unknown: dont turn around...
unknown: step down...
unknown: who allowed you in here?
- i just went in
	unknown: oh i see...[br]snopping around other peoples business huh
- helsie allowed me
	set {memo} = true
	[wait time="0.4"]
	unknown: is that so...[br]i guess this is what you get,for trying to be nice to people
unknown: put your hands behind your back
i should follow what she says
[wait time="0.4"]
...
something hit my head
[wait time="1.0"]
[background fade="0.0"]
looks like im in the bed once again...[br]it seems i blacked out for a little bit
helsiebot: i cant believe this...[br]i leave you unsupervised for a minute and that happens
join helsiebot right
helsiebot: i thought we were understanding each other...[br]but i guess i was wrong...
helsiebot: *sigh*... again...
if {memo} == true:
	helsiebot: and futher more you lied about me giving you clearance
	it seems helsie is very  [color=#FF0000]distrustful[/color] of me now...[br] i should be more careful from now on...
	set {points} -= 10
helsiebot: do you have any thing to say for yourself?
- the lady...
	helsiebot: well, i apologize for her behavior
- im sorry...
	helsiebot: ...
	it seems my words are not geting thru her
- the pictures...
	i told her about the pictures...
	helsiebot (helsie_sad): huh?[br] you should forget about them...
	...she seems uncomfortable...
helsiebot (helsie_talk): anyway the detetive is here to talk with you
[wait time="1.0"]
two people walk thru the door
unknown: hey guys, sorry for the delay
unknown: some dude was causing a roucks over some ice cream, can you believe that?
unknown: you must be {player_score}, right?!
- spot on
- yes
unknown: how you feeling?
- fine
- i got hit in the head earlier
	unknown: to be honest with you, i already know that[br] sorry kiddo nothing can be done about that
unknown: well, pleased to meet you, my name is  [color=#FF0000]Dewolf[/color]
unknown: so withou further ado, let's begin
[wait time="1.0"]
looks like the detective brought some files with him, but...[br] it doesnt appear to be the same ones that i saw before...
unknown: so two days ago, an attack was made in the city's urban area...
unknown: destroying everything in the area, like is calling the vigilantee's
unknown: the vigilantes acted to repel the threat, but the action moved near the forest part of the city 
unknown: after the battle we found you there...
unknown: most interesting part of this, is that you're found unscrapped by the attack
