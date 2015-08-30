### What's new in GFM version 3:

**Breaking changes:**
- `gfm:image` now uses the `imageformats` package as a dependency (https://github.com/lgvz/imageformats). The function for image loading is still `loadImage` and should work identically. This unbreaks JPEG loading. `gfm.image.stb_image`is gone. No more GIF loading but I don't know if it even worked and you get TGA loading instead.
- `gfm.math.funcs.min` and `gfm.math.funcs.max` were removed since they already exist in `std.algorithm`.
- **The `close()`functions are all gone!** The new behaviour of destructors is to assert if an actual resource release happen while called by the GC (this assert does not trigger in release mode). So relying on the GC for accidental resource release is now a bug. You can use `.destroy` instead to call the destructor for a class object in replacement for calling `close()`.
- `gfm:math`is not compatible anymore with front-ends prior 2.066

**Features:**
- Derelict loaders aren't unloaded anymore when the library object disappear. Should allow eg. other OpenGL libraries to work with GFM.

