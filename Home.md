# Todo

* Add more error checking
* Functions to iterate mo files
* Deal with collections of mo files (for several languages at once)
* Come up with a proper name

# Hmm

`MoFile` is `GInitable`, but we still have to handle the object being invalid if the user sets a wrong filename later. So maybe it should not be.