On this page is documentation for all the methods in the PlayerSkins module. Its methods are included in Fishbans, so you can call them simply by doing Fishbans.method.

## Methods
### get_player_head
Gets the iamge for the front face of the player head.

#### Arguments
* `username` (`String`) The username to get the head of.
* `size` (`Fixnum`) The width of the image to get.

#### Return
* `ChunkyPNG::Image` The ChunkyPNG instance of the head.

### get_player_front
Gets the image for the entire front of the player.

#### Arguments
* `username` (`String`) The username to get the front of.
* `size` (`Fixnum`) The width of the image to get.

#### Return
* `ChunkyPNG::Image` The ChunkyPNG instance of the image.

### get_player_skin
Gets the image for the player's raw skin.

#### Arguments
* `username` (`String`) The username to get the skin of.
* `size` (`Fixnum`) The width of the image to get.

#### Return
* `ChunkyPNG::Image` The ChunkyPNG instance of the skin.
