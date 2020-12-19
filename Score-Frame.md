# scores
> extends JFrame.

## Data Structor & Fields:
* A Image _back_ which is the backround.
* A Graphics2D _g2D_.
* A game_service _game_.

## Functions:
* A regular constructor (uses the regular constructor it extends).
* getGrade is the function that extract the grade that needs to be print from the game.toString. It uses the JSONObject function.
* Paint is the function that paint the frame. It is painting the backround image and the caption (the grade). It is using the function "drawCenteredString".
* drawCenteredString is the function that sets the caption in the middle of the frame and draws it.