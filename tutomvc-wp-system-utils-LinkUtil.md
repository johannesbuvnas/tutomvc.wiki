tutomvc\wp\system\utils\LinkUtil
===============

LinkUtility




* Class name: LinkUtil
* Namespace: tutomvc\wp\system\utils



Constants
----------


### PATTERN_YOUTUBE_ID

    const PATTERN_YOUTUBE_ID = "#(?<=v=|v\/|vi=|vi\/|youtu.be\/)[a-zA-Z0-9_-]{11}#"





### PATTERN_VIMEO_LINK

    const PATTERN_VIMEO_LINK = "/https?:\/\/(?:www\.)?vimeo\.com\/\d{6}/"





### PATTERN_VIMEO_ID

    const PATTERN_VIMEO_ID = "/(https?:\/\/)?(www\.)?(player\.)?vimeo\.com\/([a-z]*\/)*([0-9]{6,11})[?]?.*/"







Methods
-------


### isVideoLink

    mixed tutomvc\wp\system\utils\LinkUtil::isVideoLink($url)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $url **mixed**



### getYouTubeID

    mixed tutomvc\wp\system\utils\LinkUtil::getYouTubeID($url)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $url **mixed**



### isVimeo

    mixed tutomvc\wp\system\utils\LinkUtil::isVimeo($url)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $url **mixed**



### getVimeoID

    mixed tutomvc\wp\system\utils\LinkUtil::getVimeoID($url)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $url **mixed**


