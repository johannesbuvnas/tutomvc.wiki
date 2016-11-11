tutomvc\wp\utils\WordPressUtil
===============






* Class name: WordPressUtil
* Namespace: tutomvc\wp\utils







Methods
-------


### getAllTerms

    mixed tutomvc\wp\utils\WordPressUtil::getAllTerms($post)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $post **mixed**



### verifyNonce

    mixed tutomvc\wp\utils\WordPressUtil::verifyNonce($nonceID, $name)

Check if is set and verify nonce ID.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $nonceID **mixed**
* $name **mixed**



### getPageTitle

    mixed tutomvc\wp\utils\WordPressUtil::getPageTitle()

Construct a page title.



* Visibility: **public**
* This method is **static**.




### getThemeAssetURL

    mixed tutomvc\wp\utils\WordPressUtil::getThemeAssetURL($assetName)

Get URL of asset within theme.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $assetName **mixed**



### getPostPreviewContent

    mixed tutomvc\wp\utils\WordPressUtil::getPostPreviewContent($post, $words, $more)

Get the excerpt of post.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $post **mixed**
* $words **mixed**
* $more **mixed**



### getPostImages

    mixed tutomvc\wp\utils\WordPressUtil::getPostImages($post)

Get all img tags.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $post **mixed**



### getPostContent

    mixed tutomvc\wp\utils\WordPressUtil::getPostContent($post)

Get the content of post.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $post **mixed**



### getPostDate

    mixed tutomvc\wp\utils\WordPressUtil::getPostDate($post, $dateFormat)

Get the date of post.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $post **mixed**
* $dateFormat **mixed**



### formatDate

    mixed tutomvc\wp\utils\WordPressUtil::formatDate($date, $dateFormat)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $date **mixed**
* $dateFormat **mixed**



### getPostCategoryCloud

    mixed tutomvc\wp\utils\WordPressUtil::getPostCategoryCloud($post)

Get a list / "cloud" of categories.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $post **mixed**



### uploadAttachment

    mixed tutomvc\wp\utils\WordPressUtil::uploadAttachment($url, $postID, $description)

Uploads attachment from URL, returns WP attachment URL or WP Error object.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $url **mixed**
* $postID **mixed**
* $description **mixed**



### uploadAttachmentFromByteArray

    mixed tutomvc\wp\utils\WordPressUtil::uploadAttachmentFromByteArray($fileName, $byteArray, $postID, $description)

Uploads attachment from data, returns WP attachment URL or WP Error object.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $fileName **mixed**
* $byteArray **mixed**
* $postID **mixed**
* $description **mixed**



### uploadAttachmentFromData

    mixed tutomvc\wp\utils\WordPressUtil::uploadAttachmentFromData($fileName, $data, $postID, $description)

Uploads attachment from data, returns WP attachment URL or WP Error object.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $fileName **mixed**
* $data **mixed**
* $postID **mixed**
* $description **mixed**



### isCurrentlyEditingPostType

    mixed tutomvc\wp\utils\WordPressUtil::isCurrentlyEditingPostType($postType)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $postType **mixed**



### getImage

    mixed tutomvc\wp\utils\WordPressUtil::getImage($imageID, $imageSize)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $imageID **mixed**
* $imageSize **mixed**



### getAttachmentByFilename

    mixed tutomvc\wp\utils\WordPressUtil::getAttachmentByFilename($filename)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $filename **mixed**


