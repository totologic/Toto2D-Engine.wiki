### On dependencies

Currently Toto2DEngine is in alpha version. The main drawback of that version is a naughty dependency to [GLM](http://glm.g-truc.net/), which is included in the sources to make things easier. The next version will fix that.

Toto2DEngine is not dedicated to context initialization. But because it can be a very tedious task, a SetContext class is included, which as been written from the examples shipped with the Raspberry PI. It will initialize easily for you a fullscreen openGL context. For convenience, the examples will use it.

Toto2DEngine is not either dedicated to image loading. But because you will need to load atlas images, a copy of [STBI_IMAGE](https://github.com/nothings/stb) is included. It can load images files easily and efficiently. For convenience, the examples will use it.


### Installation

We assume you have Raspbian installed on your Raspberry PI. It important to notice because Raspbian is shipped with a bundle of pre-installed libraries being essential to the Raspberry programmation.

Knowing that, you just need to copy the Toto2DEngine source folder at the following destination on your Raspberry PI:

_/opt/vc/src/hello_pi/Toto2DEngine_


### Hello World

Create a new directory _HelloWorld _at the following destination on your Raspberry PI:

_/opt/vc/src/hello_pi/HelloWorld_

Copy the _Makefile_ in that folder.

Create a new _main.cpp_ file. Include the following:

    #include <iostream>
    using namespace std;
    #include "SetContext.h"
    #include "SetContext.cpp"
    #include "Toto2DEngine.h"
    #include "Toto2DEngine.cpp"
    #include "stb_image_aug.h"
    #include "stb_image_aug.c"


Then add the following main function:

    int main(int, char**)
    {
        // set the openGL context:
        SetContext setContext;
        setContext.setContext();
        
        // retrieve the screen size
        uint32_t screenWidth = setContext.getScreenWidth();
        uint32_t screenHeight = setContext.getScreenHeight();
        
        // init Toto2DEngine with the relevant infos
        Toto2DEngine toto2d;
        toto2d.init(screenWidth, screenHeight, setContext.getDisplay(), setContext.getSurface());
        
    }