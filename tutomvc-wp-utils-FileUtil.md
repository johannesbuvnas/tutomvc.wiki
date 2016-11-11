tutomvc\wp\utils\FileUtil
===============






* Class name: FileUtil
* Namespace: tutomvc\wp\utils







Methods
-------


### filterFileReference

    mixed tutomvc\wp\utils\FileUtil::filterFileReference($fileReference)

Fixes slashes in a file reference.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $fileReference **mixed**



### extractFilename

    string tutomvc\wp\utils\FileUtil::extractFilename($fileReference)

Extract only the filename from a URL / file path.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $fileReference **mixed**



### import

    mixed tutomvc\wp\utils\FileUtil::import($library, $ignoredPaths, $usortMethod)

Import into scope.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $library **mixed**
* $ignoredPaths **mixed**
* $usortMethod **mixed**



### getImportScope

    \tutomvc\wp\utils\array. tutomvc\wp\utils\FileUtil::getImportScope($directory, $ignoredPaths, $autofixPaths)

Collects all PHP-files within a directory and subdirectories.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $directory **mixed**
* $ignoredPaths **mixed**
* $autofixPaths **mixed**


