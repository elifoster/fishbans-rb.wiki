On this page is documentation for all the methods in the general Fishbans module.

## Methods
### get_all_bans
Gets all bans on a user.

#### Arguments
* `username`: (`String`) The username to check.

#### Return
* `Hash` of arrays containing info on the user's bans.
* `Nil` if the user is not banned anywhere.
* `String`, if the request failed, containing the error string.

### get_ban_service
Gets all bans for a given service for a user.

#### Arguments
* `username`: (`String`) The username to check.
* `service`: (`String`) The service to check. Can be any of the values in the `@services` array.

#### Return
* `Hash` of arrays containing info on the user's ban.
* `false` if the `service` is not an accepted value.
* `Nil` if the user is not banned in that service.
* `String` containing the error string if the request failed.

### get_total_bans
Gets the total number of bans that the user has.

#### Arguments
* `username`: (`String`) The username to check.

#### Return
* `Int` the number of bans the user has.
* `String` the error string if the request failed.

### get_total_bans_service
Gets the total number of bans by service that the user has.

#### Arguments
* `username`: (`String`) The username to check.
* `service`: (`String`) The service to check. Can be any of the values in the `@services` array.

#### Return
* `Int` the number of bans the user has in that service.
* `false` if the `service` is not an accepted value.
* `String` the error string if the request failed.

### get_userid
Gets the Minecraft UUID for the user.

#### Arguments
* `username`: (`String`) The username to get the ID for.

#### Return
* `String` the user's UUID, or an error string if the request failed.

### get_username_history
Gets username history for the user.

#### Arguments
* `username`: (`String`) The username to get the username history for.

#### Return
* `Array` of old usernames as `String`s
* `String` the error string if the request failed.