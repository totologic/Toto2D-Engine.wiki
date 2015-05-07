# On dependencies

Currently Toto2DEngine is in alpha version. The main drawback of that version is a naughty dependency to [GLM](http://glm.g-truc.net/), which is included in the sources to make things easier. The next version will fix that.

Toto2DEngine is not dedicated to context initialization. But because it can be a very tedious task, a SetContext class is included, which as been written from the examples shipped with the Raspberry PI. It will initialize easily for you a fullscreen openGL context. For convenience, the examples will use it.

Toto2DEngine is not either dedicated to image loading. But because you will need to load atlas images, a copy of [STBI_IMAGE](https://github.com/nothings/stb) is included. It can load images files easily and efficiently. For convenience, the examples will use it.


# Installation

We assume you have Raspbian installed on your Raspberry PI. It important to notice because Raspbian is shipped with a bundle of pre-installed libraries being essential to the Raspberry programmation.

Knowing that, you just need to copy the Toto2DEngine folder at the following destination on your Raspberry PI:

**/opt/vc/src/hello_pi/Toto2DEngine**


# Hello world
