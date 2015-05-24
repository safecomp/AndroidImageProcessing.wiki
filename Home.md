Android Image Processing is a simple Image Processing Library with exemplar activities that demonstrate application of some image processing concepts   
this Library is implemented in pure java and it's main purpose is to be educational and not functional , i tried to implement algorithms clearly and don't make them complex so the performance of this library is not very good but in many cases is acceptable , for better performance i encourage you to use RenderScript 

the first image processing utility is Dithering class that consist of famous dithering algorithms

i used the following Gray-Scale image of Lena to test dithering methods

![](https://raw.githubusercontent.com/safecomp/AndroidImageProcessing/master/AndroidImageProcessing/res/drawable/lena_gray_scale.jpg)

 [Dithering Class](https://github.com/safecomp/AndroidImageProcessing/blob/master/AndroidImageProcessing/src/safecomp/ir/androidimageprocessing/Dithering.java) consist of 16 different monochrome dithering algorithms , you can use these algorithms by calling the following methods : 

ordered2By2Bayer  

ordered3By3Bayer  

ordered4By4Bayer  

ordered8By8Bayer  

floydSteinberg  

jarvisJudiceNinke  

sierra  

twoRowSierra  

sierraLite  

atkinson   

stucki   

burkes   

falseFloydSteinberg   

simpleLeftToRightErrorDiffusion   

randomDithering   

simpleThreshold  


more about dithering [http://en.wikipedia.org/wiki/Dither](http://en.wikipedia.org/wiki/Dither)

[TemperatureAdjustment](https://github.com/safecomp/AndroidImageProcessing/blob/master/AndroidImageProcessing/src/safecomp/ir/androidimageprocessing/TemperatureAdjustment.java) currently consist of a simple but practical method to change image temperature , you can use this class to make your image cold or warm ;-)
 
