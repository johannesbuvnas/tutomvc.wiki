tutomvc\wp\notification\NotificationModule
===============






* Class name: NotificationModule
* Namespace: tutomvc\wp\notification



Constants
----------


### SESSION_COOKIE

    const SESSION_COOKIE = "com.tutomvc.system.session.cookie.notifications"





### TYPE_UPDATE

    const TYPE_UPDATE = "updated"





### TYPE_ERROR

    const TYPE_ERROR = "error"





### TYPE_UPDATE_NAG

    const TYPE_UPDATE_NAG = "update-nag"







Methods
-------


### add

    mixed tutomvc\wp\notification\NotificationModule::add($content, $type, $addAsSessionCookie)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $content **mixed**
* $type **mixed**
* $addAsSessionCookie **mixed**



### getInstance

    \tutomvc\wp\notification\NotificationModuleFacade tutomvc\wp\notification\NotificationModule::getInstance()





* Visibility: **public**
* This method is **static**.




### getProxy

    \tutomvc\wp\notification\NotificationProxy tutomvc\wp\notification\NotificationModule::getProxy()





* Visibility: **public**
* This method is **static**.



