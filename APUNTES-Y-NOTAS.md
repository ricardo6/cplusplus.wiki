====================================== shared libs =============================================
http://www.iram.fr/~roche/code/c++/AddNumbers.html
http://forum.train2game.com/showthread.php/157-Stanford-University-54-C-Video-Tutorials
http://www.bogotobogo.com/cplusplus/libraries.php
http://www.opensourceforu.com/2011/12/loading-library-files-in-cpp/


    //create a lib

clang++ functions.cpp -o libfunctions.so -shared -std=c++11 -fPIC

   //compile the main source file, that using the lib

 clang++ main.cpp -o run -std=c++11 -lfunctions -L.

   // execute

LD_LIBRARY_PATH=. ./run 
======================================================================================================


move semantic:

===================================================================
http://www.keithschwarz.com/coursereader.pdf
http://math.hws.edu/eck/cs225/s03/binary_trees/
http://www.sysads.co.uk/?s=drive     everithing for linux
https://www.dropbox.com/s/qspnwac7t391maz/cplusplus11-language-features.zip

==========================================repository===========================
//crear un servidor repository local con apache2
http://jmuras.com/blog/2012/git-server-with-apache-authentication-on-ubuntudebian/
http://blog.bobbyallen.me/2012/07/23/installing-a-git-server-using-apache-webdav-on-ubuntu-server-12-04/

============================================cpp==============================
http://www.genbetadev.com/cc/repaso-a-c-11-referencias-a-un-r-value

======================trie====================================================
http://simplestcodings.blogspot.com/2012/11/trie-implementation-in-c.html
http://simplestcodings.blogspot.com/p/cc-resources.html
http://dis.um.es/~ginesgm/temas/tema3-1/sld002.htm
http://blog.csdn.net/yexianyi/article/details/5574420
http://kickass.to/a-tour-of-c-bjarne-stroustrup-epub-t8190710.html# 

============================================================================================
"La filosofía está escrita en ese vasto libro que está siempre abierto ante nuestros ojos: me refiero al universo [...]. Está escrito en lenguaje matemático, y las letras son triángulos, círculos y otras figuras geométricas, sin las cuales es humanamente imposible entender una sola palabra."

"No puedes enseñar nada a un hombre, pero puedes ayudarle a descubrirlo por sí mismo."

"La duda es la madre de la invención."

"Mide lo que se pueda medir; y lo que no, hazlo medible."

"Nunca he conocido a una persona tan ignorante que me resultase imposible aprender algo de ella."

"No puedo creer que Dios nos haya dotado de sentidos, palabra e intelecto, y haya querido, despreciando la posible utilización de estos, darnos por otro medio las informaciones que por aquellos podamos adquirir."

"Primero que todo, vi la Luna tan cerca como si estuviese apenas a una distancia de dos semidiámetros de la Tierra. Después de la Luna, observé frecuentemente otros cuerpos celestes, tanto estrellas fijas como planetas, con increíble deleite."

"Todas las verdades son fáciles de entender, una vez descubiertas. La cuestión es descubrirlas."

