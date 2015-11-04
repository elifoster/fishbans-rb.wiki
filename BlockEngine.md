On this page is documentation for all the methods in the general BlockEngine module. Its methods are included in Fishbans, so you can call them via Fishbans.method_name.

## Methods
### get_block
Gets a block image by its ID and Metadata. Unfortunately it uses the old block IDs rather than the new ones, so you have to memorize those pesky integers.

#### Arguments
* `id` (`Fixnum`) The (outdated) block ID number.
* `metadata` (`Fixnum`) The metadata, if any, for the block.
* `size` (`Fixnum`) The width of the image to get.

#### Return
* `ChunkyPNG::Image` The ChunkyPNG instance of that block image.

### get_monster
Gets the monster image by its ID.

#### Arguments
* `id` (`Any`) The ID. IT will automatically prefix it with "m" if that is omitted. It doesn't matter what type it is, String, Fixnum, etc., because it will be automatically converted into a String.
* `three` (`Boolean`) Whether to get a three-dimensional monster image. The three-dimensional image is of the full-monster, while the two-dimensional image is just its face.
* `size` (`Fixnum`) The width of the image to get. For 3D images this will not be perfect, just by nature of the game and the API.

#### Return
* `ChunkyPNG::Image` The ChunkyPNG instance of that monster image.