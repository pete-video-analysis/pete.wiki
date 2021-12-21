# Getting started

## Getting the library

As of now, the only way to get the library is to build it from source.

## Using the library

In your code, include the `pete.h` header. To analyze a video with Pete, you'll need:
* The video's **dimensions** (width and height in pixels)
* The video's **fps** (rounded to integer)
* A `bool` storing whether the video has an **alpha channel**

### Creating a context

Using that data, you can create a "Pete context", in the form of a `PETE_CTX`, by calling the `pete_create_context` function.

You **must** free the context after using it to prevent memory leaks. For this, use `pete_free_ctx`.

```c
#include "pete.h"

PETE_CTX *ctx;

int main()
{
    int width, height, fps;
    bool has_alpha;

    // Somehow get these values

    ctx = pete_create_context(width, height, fps, has_alpha);

    // Use ctx for video analysis

    pete_free_ctx(ctx);
}
```

### Passing each frame of the video

Pete expects to receive each frame of the video in order. The frame must be a `uint8_t` (`unsigned char`) pointer in RGB8 or RGBA8 format. Pete analyzes a frame in the `pete_receive frame` function.

Note that Pete does not know the video's length. You must check for yourself whether you have reached the end of the video.

```c
    ...
    unsigned char *frame;

    // Allocate and set the data for the frame however you please

    pete_receive_frame(frame, ctx);
    free(frame);
    ...
```

### Callback functions

Pete utilizes three callback functions, as function pointers whose values you can set. The most important one is `pete_notify_over_three_flashes`. This function will be called if Pete detects that the video contains more than three flashes in one second (seizure risk).

The callback includes the context in which the seizure risk was detected. If you have more than one context (e.g. `ctx1` and `ctx2`), you can use this to distinguish them.

```c
void on_three_flashes(const int start, const int end, const int x, const int y, PETE_CTX *ctx)
{
    if(ctx == ctx1)
    {
        // Stuff
    }
    else if(ctx == ctx2)
    {
        // Other stuff
    }
}

pete_notify_over_three_flashes = &on_three_flashes;
```

Quick tip: if you only want to know if a video is safe or not, you can immediately stop analyzing when over three flashes are detected in a second.