# Welcome to the iReminder wiki!

The feature of iReminder is constructed by the specification of image and phrase. In general, it can be made in two ways, simple and customized: for simple method, raw text is specified; for customized method, each raw text is attached with properties in order to replace default behavior.  
There is configuration to affect certain general behavior, for example, the slideshow frequency, the font size of phrases, etc.  
Several on screen functions are also available, for example, show next/previous image, delete image, etc.
  
# Outline
<a href='https://github.com/r-kan/iReminder/wiki#simple-method'>Simple method</a>  
<a href='https://github.com/r-kan/iReminder/wiki#customized-method'>Customized method</a>  
<a href='https://github.com/r-kan/iReminder/wiki#configuration'>Configuration</a>  
<a href='https://github.com/r-kan/iReminder/wiki#on-screen-functions'>On screen functions</a>  
<a href='https://github.com/r-kan/iReminder/wiki#faq'>FAQ</a>  

Let's start from the most basic usage.
  
# Simple method  
Raw text can be specified by command line, or by list files (extension name .list) such that each raw text is separated by new line:  
```shell
iReminder image [image …] [-p phrase]
```
For example,  
```shell
iReminder cat -p "what kind of cat shall I adopt?"
```
, or
```shell
iReminder color_of_cats.list -p name_of_cats.list

// file 'cat.list'
black cats
brown cats

// file 'cat_names.list'
name it 'Puppy'?
name it 'Yummy'?
```
  
  
The simple method adopts an ‘even’ way: each image and phrase is selected in equal chance. On the other hand, the customized method breaks even by specifying weights. It also provides flexibility in searching images and generating sentences.  

# Customized method  
The customized method takes usage of the json file format. The fastest way to realize how customization can achieve is through examples. Detailed documentation adopts <a href='http://json-schema.org'>JSON Schema</a> is also available <a href=''>here</a>.  

If one pattern is expected to appear two times more than the other, we can have the following:
```json
// file 'image_weight.son'
{   
  "image":   
  {     
    "patternA": {"rank": {"kind": "WEIGHT", "value": 1}},     
    "patternB": {"rank": {"kind": "WEIGHT", "value": 2}}   
  }
 } 
```

Another method is specify the ‘percentage’, which give an absolute appearance ratio among all patterns.  

```json
// file 'image_percentage.json'
{   
  "image":   
  {     
    "patternC": {"rank": {"kind": "PERCENTAGE", "value": 25}},     
    "patternD": {"rank": {"kind": "PERCENTAGE", "value": 50}}   
  }
 }
```

If phase is expected only to be attached with certain image, then we can group it and specify the image as the ‘target’ property.  
```json
// file 'phrase_target.json'
{   
  "phrase with target":   
  {     
    "target": ["patternA", "patternD"],     
    "sentence": "This sentence applies for patternA and patternD images"    
  }
 }
```

An inspiring way to create ‘sentences’ is to relates with the target image.  
```json
// file 'image_animation.json'
{   
  "image":   
  {     
    "Wreck-It Ralph": {"attribute": {"main_actor": ["Ralph", "Vanellope"]}},
    "Inside Out": {}   
  }
 }

// file 'phrase_dynamic.json'
{
  "dynamic phrases":   
  {     
    "target": "image_animation",     
    "sentence":     
    {       
      "var(main_actor)：I starred in var(`pattern)!": {"default_value": {"main_actor": "main actor of var(`pattern)"}}     
    }   
  }
}
```
Here, the ‘attribute’ property of image, enclosed by the ‘var(‘, ‘)’ pair, is referenced to build a more creative sentence. In addition, var(`pattern) is used to reference the image pattern itself, and ‘default_value’ shall be specified when corresponding attribute does not exist for certain image patterns.  
  
  
The most important entry in configuration is the GCS certificate, i.e., cx and api_key. Other entry gives general control to how images and phases are processed.  
  
# Configuration  
**[search]**   
`api_key`=api_key acquired from **GCS**  
`cx`=cx acquired from **GCS**  
`search_latency`=n (default: 3)  
* n: the frequency to have image search, the lower the more frequent doing search  

**[global]**  
`data_location`=home  
* home: the directory pictures and program files (.pickle) reside

**[image]**  
`slideshow_frequency`=n (default: 10)  
* n: the frequency in second to have slideshow  

**[phrase]**  
`ratio`=n (default: 100)  
* n: a fixed percentage ratio (0-100) to show phrase  
  
`font_size`=n (default: 64)  
* n: phrase font size in pixel  
  
  
At run time (browsing), several viewing functions are provided. They are enabled/disabled through specific keyboard buttons.  

# On screen functions  
| key        | function           |
| ------------- |:-------------:|
| h \| H | switch on screen help      |
| i \| I | switch on screen info      |
| p \| P | pause \| continue      |
| q \| Q | quit program     |
| -> (right arrow) | next picture      |
| <- (left arrow) | previous picture      |
| + | increase picture rank     |
| - | decrease picture rank     |
| esc      | switch fullscreen |
| backspace (Windows \| Linux)      | remove picture      |
| delete (OSX) | remove picture      |

The following sections cover some technical details. Check it only when you are interested to corresponding topics.  

# FAQ  
* When and how GCS (Google Custom Search) is issued?  
As GCS is either paid or free in limited search requests, iReminder adopts a conservative way in issuing a search.  
Conceptually, a search with less new result causes longer time to next search. In some sense it then guarantees little wasted search requests. In practice, one search action in iReminder get 60 image urls by 6 times of GCS request of 10 results. We can modify the value of **Configuration->search->search_latency** to change the search rate, if the default setting does not make use of GCS very well.  
For example, a typical free account has a limit of 100 requests per day, and thus iReminder can search up to 100 / 6 = 16 image patterns. If somehow there is a lot more patterns than 16, then some patterns may have no chance to search, due to the limit is too quick to meet. By largering the value of **search_latency**, the overall search rate is lower, and thus the situation can be alleviated.