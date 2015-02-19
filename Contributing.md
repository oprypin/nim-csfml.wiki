Contributing
============

The main way to contribute to *nim-csfml* is to use it and report issues.

Pull requests that directly change <em>src/private/csfml\_\*\_gen.nim</em> will not be accepted, because these files are automatically generated. Then again, it is difficult to get into the generator code, so it may be best to just describe the problems you have.

Otherwise, all kinds of contributions are welcome, including code review.

Feel free to add nice examples of using *nim-csfml* to this wiki.

Troubleshooting
===============

If you're having problems making *nim-csfml* work, the most likely cause is incorrectly installed dependencies. The message such as `could not load: libcsfml-graphics.so` does not necessarily mean that the library was not found; maybe CSFML just doesn't work. So first make sure that you can run the following C program:

```c
#include <SFML/Window.h>

int main() {
    sfVideoMode mode = {800, 600, 32};
    sfWindow* window = sfWindow_create(mode, "CSFML works!", sfDefaultStyle, NULL);
    while (sfWindow_isOpen(window)) {
        sfEvent event;
        while (sfWindow_pollEvent(window, &event)) {
            if (event.type == sfEvtClosed)
                sfWindow_close(window);
        }
        sfWindow_display(window);
    }
    sfWindow_destroy(window);
    return 0;
}
```
`gcc -lcsfml-window -lcsfml-system main.c` or same with `clang`

One of the typical problems is incomatible versions of SFML and CSFML. CSFML lags behind with updates, so you may need to get an older matching version of SFML.