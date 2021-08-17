By default, KaraokeType doesn't support decimals for `"s"`

You can change this by cloning this project and editing game.js

## game.js

Start by going to line 243 in your lucky text editor and change 1000 on the first timer to 500 if you want to use .5 on your song
```
  let startGame = function() {
    if (!started) {
    started = true;
    resetValues();
    // playsong(audioname);
    updateQuoteS();

    // clear old and start song new timer
    clearInterval(timer);
    timer = setInterval(updateTimer, 1000); // CHANGE THIS IF YOU WANT TO ADD DECIMALS TO YOUR SONG
    timer2 = setInterval(updateScore, 1000);
    koi_song = playsong(url);
    koi_song.play();
    } else {
    console.info("Game already started, not re-starting...");
    }
  }
```
You can change it even lower to 250 if you want, but then the time value starts glitching out on the website

After this, don't forget to change the score values too at line 165
```
  let updateTimer = function() { // CHANGE THESE ACCORDINGLY TO THE TIME | IF YOU DIVIDE THE TIMER BY 4, DIVIDE THESE BY 4 TOO!
    if (timeLeft > 0) {
    // decrease the current time left
    timeLeft = timeLeft - 1;

    // increase the time elapsed
    timeElapsed = timeElapsed + 1

    // Updates scoregiven to then let the text be updated by updateScore()
    scoreGiven += 5;

    } else {
    // finish the game
    finishGame();
    }
  }
```

For example: I changed 1000 to 500 (divided by 2) so I'm going to divide these values by 2 too

`timeLeft = timeLeft - 0.5`
`timeElapsed = timeElapsed + 0.5`
`scoreGiven += 2.5`
