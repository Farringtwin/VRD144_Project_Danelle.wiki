# **Untitled Rhythm Game**
Working Title idea "Rhythm and Soul"?

## Game Concept:
Rhythm forms the heart of music, but the notes and instruments form the melody and soul.  The overarching World/Story Concept for the game is to explore the idea that our differences and similarities are what makes us all work together, as illustrated thematically through discussion of harmony via color and music.  While this will mostly effect the story and art (not yet in development), this idea of many disparate things coming together to make something beautiful and fun will be demonstrated in gameplay through the breakdown of the standard rhythm game 'notes' to represent different instruments.  This should allow for complexity of play and a decent difficulty curve capability without simply 'spamming' more notes at the player but instead weaving together a more complex variety of 'instruments' in the song.

## **INSPIRATIONS:** 

**Deemo:Reborn**- I wish to expand the concept introduced with this game of having an explorable, unlockable world and story as framework for the rhythm game aspect itself.  (Not yet in Development)  As well, the simplicity of the UI during the game mode is a big inspiration for how I wish to set up the one for this one.

**Beat Saber**- Beat Saber illustrates the type of note movement and placement I wish to incorporate into the game.  The notes flow from back to front towards the player instead of side to side or up and down like the standard rhythm game, which allows for the placement itself on the screen to be part of the challenge of hitting the note instead of just if it is on the beat.  As well, this game sparked the idea that VR enables the reading of the motion, angle, etc of the controller through the entire collision with the note, which helped inspire how I might create the different instrument interactions.

**Theatrhytm Series**- While it's likely in other games as well, this is the first game I saw including a combination of taps and slides and directionality for the notes.  I have incorporated the idea of sliding notes into the Vocal and Strings interactions.  As well, the presentation of the story characters performing actions in the background behind the music is one I would like to incorporate when I reach the story and animation phase.

## **Game Play**
While playing the game, the player will be required to perform certain controller actions in certain locations when the indicators hit that location.  Different ‘instruments,’ and thus different controller actions, are indicated by different color of symbols, and must be performed when the symbol reaches the notation line and position.  Notes will progress toward the player back to front, with the proper timing for interaction with the note - the 'beat'- being when the note reaches the plane of the UI in front of the player. 

**UI**: The UI is themed to present like a musical notation bar, with the notes coming in at 5 different heights corresponding to the bars of the notation. The player must perform the proper interaction for each note when the note has collided with it's corresponding bar.  Score, Song Title, and Combo information will be displayed within the notation, thematically placed to resemble part of the notation.

**Interactions**:
* Percussion- White – strike down against the corresponding ‘drum’ spot -Look into adding cymbals as a secondary advanced mechanic, as an after class * polishing project
* String- Blue – hold trigger and slide left and right against the notation line until finished
* Plucked- Red- pull towards self (like a pluck or a strum)
* Black- Vocals- hold trigger and slide vertically up and down until finished. (These will be added to final project depending on available time)
* Brass-Yellow- press/hold the corresponding finger triggers
* Winds-Green - press/hold the corresponding finger with controller held sideways
* Keyboard – violet – strike down with controller against the notation line

**Locomotion**: Within the rhythm portion of the game, locomotion will be restricted to room scale movement, as scene in Beat Saber and Deemo.  The environment of the game room will extend beyond the player in order to show the notes easily.
> Note for Development- As I wish for the room to include a modeled environment and animated characters, to include diagetic elements such as patterns or the models themselves reacting depending on score (such as a tree blooming if you reach 2000 pts, etc), I will need to test to see if this becomes to busy if set on the same plane as the notes themselves, or if elevating the notes and player above is a better solution, though I worry having no floor may become disconcerting to some players.

## **The Music Room:**
As the game is still in the development stage, the Music Room will be a staging area for testing and presenting the various mechanics until the Story and World can be built.  Currently it is being developed as a tutorial-like function to the game play mechanics.

The Music Room contains music stands next to instruments representing the various instrument groups.  On each musical stand will be written instructions on how to recognize and 'play' the notes of that specific group. (Lessons on creating custom textures in progress).  The instruments themselves can be interacted with to produce appropriate sounds, just for the fun and immersion factor (Note for Development: Currently each only Drum, Guitar and keyboard play sound as I had to rebuild the room, and additional efforts where directed towards meeting the finals criteria. Wind, Mic, and Brass have not been setup, and the violin is no longer working as designed and I do not have the time to trouble shoot it.)
(To be Constructed as more I learn more gameplay coding)
Across the from the instruments and stands will be a conductor stand where the play can place the instrument to launch a practice for the instrument group.  As well there will be a book of sheet music with song titles to choose from, which will launch sample songs to play.  Upon selection, the stand will fade, the Music Notation UI will appear, and the song/practice round will begin, with the conductor stand returning upon completion.  First iteration development will have the game elements appear within the Music Room for ease of play and testing, with an intention of polishing up to include creating a small Test Room that will load instead with the chosen song to begin  testing and implementation of the environment and diagetic factors as mentioned above. (For testing purposes, I currently have three sheets of "music" floating next to the stand that will load the corresponding "song" into the TestLoadRoom.  A stand-in menu has been added to unlock and play the various "practice songs")


