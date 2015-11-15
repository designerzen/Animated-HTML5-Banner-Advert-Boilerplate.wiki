Once you have edited your _options.json_, you should really start here, with the built in template system. 

Templates are simple text files that can be edited that create your html ( and manifest.js files ) in an automated and rapid fashion.

You do not have to edit them at all but by changing them, this will allow you to quickly generate many html files from one single template, or from a range of templates if you so wish. As most banner ads contain similar content, but span different sizes or languages, this can be a real time-saver.


###To Create templates###

Firstly _ensure that you have editted the options.json_ with your appropriate settings.
Pay close attention to types (remove any that don't apply) and variants...
And add as many variants as you wish (these are the duplicate templates named accordingly)

Types are the required sizes for the campaign. You can use any of the following :

##Generic##
```
"banner", 
"halfBanner", 
"halfPage", 
"leaderboard", 
"mpu", 
"skyscraper", 
"verticalBanner", 
"wideSkyscraper
```

##Mobiles##
```
"mobileBanner",
"mobileMpu",
"mobileLeaderboard",
```

##Expandables##
```
"expandableLeaderboard",
"expandableMpu",
"expandableSkyscraper",
"expandableWideSkyscraper",
"expandableHalfPage",
"expandableBanner",
"expandableVerticalBanner",
"expandableHalfBanner",
"expandableBanner",
"expandableMpu",
"expandableLeaderboard"
```

Variants can be anything you want 

Languages are for multi-language ads and helps create a maintainable workflow.

> eg. 'en', 'th', 'hk', 'de'

If you have common elements on all of your pages, you can edit the **template.jade partial** as these will be cloned into your templates. 

You can use the shortcut **#{type}** wherever you want to have type specific elements (mpu/skyscraper/banner etc).
The shortcuts **#{width}** and **#{height}** are also available if you wish to use them!

Then in command prompt run

> gulp scaffold

to create both jade template files for adding in your content, and a project manifest for each size.

This creates a series of Jade files that just require personalisation of content - ready for adding in your text, images and animated elements.

_NB. if you just want jade (templates) or javascript manifests_

> gulp templates

> gulp manifest
