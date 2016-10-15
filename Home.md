Welcome to the iReminder wiki!

The feature of iReminder is constructed by the specification of image and phrase. In general, it can be made in two ways, simple and customized: for simple method, raw text is specified; for customized method, each raw text is attached with properties in order to replace default behavior.  
There is configuration to affect certain general behavior, for example, the slideshow frequency, the font size of phrases, etc.  
Several on screen functions are also available, for example, show next/previous image, delete image, etc.
  
Let's start from the most basic usage.
  
* Simple method  
Raw text can be specified directly by command line, or by a list file (extension name .list) such that raw text is separated by new line.  
// TODO: usage and example  

The simple method adopts an ‘even’ way: each image and phrase is selected in equal chance. On the other hand, the customized method breaks even by specifying weights. It also provides flexibility in searching images and generating sentences.  

* Customized method  
The customized method takes usage of the .json format file. Full detailed reference, documentation can be found [here(TODO)]. The fastest way to realize how customization can achieve is through examples.  
// TODO: example 'WEIGHT'  
// TDDO: example 'PERCENTAGE'  
// TODO: example 'TARGET'  
// TODO: example 'relates with image'  
  
The most important entry in configuration is the GCS certificate, i.e., cx and api_key. Other entry gives general control to how images and phases are processed.  

* Configuration  
// TODO: search  
// TODO: image  
// TODO: phrase  
  
At run time (browsing), several viewing functions are provided. They are enabled/disabled through specific keyboard buttons.  

* On screen functions  
// TODO:  

The following sections cover some technical details. Check it only when you are interested to corresponding topics.  

* FAQ  
When and how GCS is issued?  