# Todo

* Functions to iterate mo files
* Deal with collections of mo files (for several languages at once)
* Come up with a proper name
* `nstrings` as property

# Hmm

`MoFile` is `GInitable`, but we still have to handle the object being invalid if the user sets a wrong filename later. So maybe it should not be. If it's not, how do we get the `GError` out of _set_name that's called during construction to return from `mo_file_new`?