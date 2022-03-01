Below are the modifications to the script that _should_ allow your Discord profile to display the name of the game you are playing, This was haphazardly written and will likely break something, I eventually plan to debug and integrate it into the official release when I am motivated to do so.  
This will only ever be supported in the .py version of the script unless i have a major breakthrough.
# class GatherDetails(object):
add a new line, 
```python
self.prevGame = ""
```

# def validate(self):
add the following after the "print("validate():   ", self.gameImage)" line
```python
 # INDIVIDUAL GAME CODE HERE
        if self.prevGame != self.gameImage:
            print("New game found, recreating Presence")
            setup.RPC.close()
            if self.gameImage == "counter_strike_global_offensive_":      # validated name of game
                setup.RPC = Presence('948150362777468990')      # client_id/Application ID of new App
                setup.RPC.connect()

            elif self.gameImage == "mmcm_":                       # validated name of game (EVERY IF STATEMENT AFTER THE FIRST MUST USE ELIF)
                setup.RPC = Presence('948157006852812821')      # client_id/Application ID of new App
                setup.RPC.connect()
            else:
                setup.RPC = Presence('780389261870235650')      # original client_id
                setup.RPC.connect()
            self.prevGame = self.gameImage
```
As shown, each game you want to display as your presence requires a new Discord developer application ID, where you would go and upload an image with **the same name as _self.gameImage_**.
To add another game, you would write an elif statement, cheking for _self.gameImage_ to equal the validated name of the game.
# while True:
change
```python
setup.RPC.update(details=details.gameName, state=details.CPUandRSX, large_image=details.gameImage, start=timer)
```
to
```python
setup.RPC.update(details=details.CPUandRSX, large_image=details.gameImage, start=timer)
```