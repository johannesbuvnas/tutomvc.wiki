# Tuto MVC API

## Table of Contents

* [ActionCommand](#actioncommand)
    * [register](#register)
    * [execute](#execute)
    * [remove](#remove)
    * [setName](#setname)
    * [getName](#getname)
    * [setExecutionLimit](#setexecutionlimit)
    * [getExecutionLimit](#getexecutionlimit)
    * [getExecutionCount](#getexecutioncount)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit)
    * [onBeforeExecution](#onbeforeexecution)
    * [initializeFacadeKey](#initializefacadekey)
    * [getFacade](#getfacade)
    * [onRegister](#onregister)
    * [getFacadeKey](#getfacadekey)
    * [__construct](#__construct)
* [AddMetaBoxesAction](#addmetaboxesaction)
    * [__construct](#__construct-1)
    * [register](#register-1)
    * [remove](#remove-1)
    * [execute](#execute-1)
    * [setName](#setname-1)
    * [getName](#getname-1)
    * [setExecutionLimit](#setexecutionlimit-1)
    * [getExecutionLimit](#getexecutionlimit-1)
    * [getExecutionCount](#getexecutioncount-1)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-1)
    * [onBeforeExecution](#onbeforeexecution-1)
    * [initializeFacadeKey](#initializefacadekey-1)
    * [getFacade](#getfacade-1)
    * [onRegister](#onregister-1)
    * [getFacadeKey](#getfacadekey-1)
* [AdminEnqueueScriptsAction](#adminenqueuescriptsaction)
    * [__construct](#__construct-2)
    * [register](#register-2)
    * [remove](#remove-2)
    * [execute](#execute-2)
    * [setName](#setname-2)
    * [getName](#getname-2)
    * [setExecutionLimit](#setexecutionlimit-2)
    * [getExecutionLimit](#getexecutionlimit-2)
    * [getExecutionCount](#getexecutioncount-2)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-2)
    * [onBeforeExecution](#onbeforeexecution-2)
    * [initializeFacadeKey](#initializefacadekey-2)
    * [getFacade](#getfacade-2)
    * [onRegister](#onregister-2)
    * [getFacadeKey](#getfacadekey-2)
* [AdminEnqueueScriptsAction](#adminenqueuescriptsaction-1)
    * [__construct](#__construct-3)
    * [register](#register-3)
    * [remove](#remove-3)
    * [execute](#execute-3)
    * [setName](#setname-3)
    * [getName](#getname-3)
    * [setExecutionLimit](#setexecutionlimit-3)
    * [getExecutionLimit](#getexecutionlimit-3)
    * [getExecutionCount](#getexecutioncount-3)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-3)
    * [onBeforeExecution](#onbeforeexecution-3)
    * [initializeFacadeKey](#initializefacadekey-3)
    * [getFacade](#getfacade-3)
    * [onRegister](#onregister-3)
    * [getFacadeKey](#getfacadekey-3)
* [AdminInitAction](#admininitaction)
    * [__construct](#__construct-4)
    * [register](#register-4)
    * [remove](#remove-4)
    * [execute](#execute-4)
    * [setName](#setname-4)
    * [getName](#getname-4)
    * [setExecutionLimit](#setexecutionlimit-4)
    * [getExecutionLimit](#getexecutionlimit-4)
    * [getExecutionCount](#getexecutioncount-4)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-4)
    * [onBeforeExecution](#onbeforeexecution-4)
    * [initializeFacadeKey](#initializefacadekey-4)
    * [getFacade](#getfacade-4)
    * [onRegister](#onregister-4)
    * [getFacadeKey](#getfacadekey-4)
* [AdminInitAction](#admininitaction-1)
    * [__construct](#__construct-5)
    * [register](#register-5)
    * [remove](#remove-5)
    * [execute](#execute-5)
    * [setName](#setname-5)
    * [getName](#getname-5)
    * [setExecutionLimit](#setexecutionlimit-5)
    * [getExecutionLimit](#getexecutionlimit-5)
    * [getExecutionCount](#getexecutioncount-5)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-5)
    * [onBeforeExecution](#onbeforeexecution-5)
    * [initializeFacadeKey](#initializefacadekey-5)
    * [getFacade](#getfacade-5)
    * [onRegister](#onregister-5)
    * [getFacadeKey](#getfacadekey-5)
* [AdminMenuAction](#adminmenuaction)
    * [__construct](#__construct-6)
    * [register](#register-6)
    * [remove](#remove-6)
    * [execute](#execute-6)
    * [setName](#setname-6)
    * [getName](#getname-6)
    * [setExecutionLimit](#setexecutionlimit-6)
    * [getExecutionLimit](#getexecutionlimit-6)
    * [getExecutionCount](#getexecutioncount-6)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-6)
    * [onBeforeExecution](#onbeforeexecution-6)
    * [initializeFacadeKey](#initializefacadekey-6)
    * [getFacade](#getfacade-6)
    * [onRegister](#onregister-6)
    * [getFacadeKey](#getfacadekey-6)
* [AdminMenuModule](#adminmenumodule)
    * [addPage](#addpage)
    * [addPageToNetwork](#addpagetonetwork)
    * [getNetworkProxy](#getnetworkproxy)
    * [getProxy](#getproxy)
    * [getInstance](#getinstance)
* [AdminMenuModuleFacade](#adminmenumodulefacade)
    * [__construct](#__construct-7)
    * [prepModel](#prepmodel)
    * [prepController](#prepcontroller)
    * [registerModule](#registermodule)
    * [getInstance](#getinstance-1)
    * [render](#render)
    * [isViewComponent](#isviewcomponent)
    * [getViewComponentRealpath](#getviewcomponentrealpath)
    * [registerCommand](#registercommand)
    * [getCommand](#getcommand)
    * [removeCommand](#removecommand)
    * [hasCommand](#hascommand)
    * [registerProxy](#registerproxy)
    * [hasProxy](#hasproxy)
    * [getProxy](#getproxy-1)
    * [getKey](#getkey)
    * [setURL](#seturl)
    * [getURL](#geturl)
    * [setRoot](#setroot)
    * [getRoot](#getroot)
    * [onRegister](#onregister-7)
    * [getCacheDriver](#getcachedriver)
    * [setCacheDriver](#setcachedriver)
* [AdminMenuPage](#adminmenupage)
    * [__construct](#__construct-8)
    * [render](#render-1)
    * [isSubmenuPage](#issubmenupage)
    * [getPageTitle](#getpagetitle)
    * [setPageTitle](#setpagetitle)
    * [getMenuTitle](#getmenutitle)
    * [setMenuTitle](#setmenutitle)
    * [getCapability](#getcapability)
    * [setCapability](#setcapability)
    * [getMenuSlug](#getmenuslug)
    * [setMenuSlug](#setmenuslug)
    * [getIconURL](#geticonurl)
    * [setIconURL](#seticonurl)
    * [getPosition](#getposition)
    * [setPosition](#setposition)
    * [getParentSlug](#getparentslug)
    * [setParentSlug](#setparentslug)
* [AdminMenuPageProxy](#adminmenupageproxy)
    * [__construct](#__construct-9)
    * [onRegister](#onregister-8)
    * [add](#add)
    * [delete](#delete)
    * [has](#has)
    * [count](#count)
    * [get](#get)
    * [getMap](#getmap)
    * [getName](#getname-7)
    * [initializeFacadeKey](#initializefacadekey-7)
    * [getFacade](#getfacade-7)
    * [getFacadeKey](#getfacadekey-7)
* [AdminNoticesAction](#adminnoticesaction)
    * [__construct](#__construct-10)
    * [register](#register-7)
    * [remove](#remove-7)
    * [execute](#execute-7)
    * [setName](#setname-7)
    * [getName](#getname-8)
    * [setExecutionLimit](#setexecutionlimit-7)
    * [getExecutionLimit](#getexecutionlimit-7)
    * [getExecutionCount](#getexecutioncount-7)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-7)
    * [onBeforeExecution](#onbeforeexecution-7)
    * [initializeFacadeKey](#initializefacadekey-8)
    * [getFacade](#getfacade-8)
    * [onRegister](#onregister-9)
    * [getFacadeKey](#getfacadekey-8)
    * [hasExecuted](#hasexecuted)
* [AjaxCommand](#ajaxcommand)
    * [register](#register-8)
    * [execute](#execute-8)
    * [remove](#remove-8)
    * [setName](#setname-8)
    * [getName](#getname-9)
    * [setExecutionLimit](#setexecutionlimit-8)
    * [getExecutionLimit](#getexecutionlimit-8)
    * [getExecutionCount](#getexecutioncount-8)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-8)
    * [onBeforeExecution](#onbeforeexecution-8)
    * [initializeFacadeKey](#initializefacadekey-9)
    * [getFacade](#getfacade-9)
    * [onRegister](#onregister-10)
    * [getFacadeKey](#getfacadekey-9)
* [ArrayUtil](#arrayutil)
    * [usortByDirectoryDepth](#usortbydirectorydepth)
* [CacheableProxy](#cacheableproxy)
    * [__construct](#__construct-11)
    * [onRegister](#onregister-11)
    * [add](#add-1)
    * [delete](#delete-1)
    * [has](#has-1)
    * [count](#count-1)
    * [get](#get-1)
    * [getMap](#getmap-1)
    * [getName](#getname-10)
    * [initializeFacadeKey](#initializefacadekey-10)
    * [getFacade](#getfacade-10)
    * [getFacadeKey](#getfacadekey-10)
    * [clear](#clear)
    * [clearAll](#clearall)
    * [setCacheExpirationTimeInSeconds](#setcacheexpirationtimeinseconds)
    * [getCacheExpirationTimeInSeconds](#getcacheexpirationtimeinseconds)
    * [getCacheGroupName](#getcachegroupname)
    * [getCacheDriver](#getcachedriver-1)
* [CheckBoxFormInput](#checkboxforminput)
    * [__construct](#__construct-12)
    * [formatOutput](#formatoutput)
    * [getElementName](#getelementname)
    * [formatFormElementOutput](#formatformelementoutput)
    * [getFormElementAttributes](#getformelementattributes)
    * [formatHeaderOutput](#formatheaderoutput)
    * [formatFooterOutput](#formatfooteroutput)
    * [setValue](#setvalue)
    * [getType](#gettype)
    * [setType](#settype)
    * [isReadOnly](#isreadonly)
    * [setReadOnly](#setreadonly)
    * [getPlaceholder](#getplaceholder)
    * [setPlaceholder](#setplaceholder)
    * [getAccept](#getaccept)
    * [setAccept](#setaccept)
    * [isAutocomplete](#isautocomplete)
    * [setAutocomplete](#setautocomplete)
    * [getSubmittedFile](#getsubmittedfile)
    * [isAutofocus](#isautofocus)
    * [setAutofocus](#setautofocus)
    * [getMin](#getmin)
    * [setMin](#setmin)
    * [getMax](#getmax)
    * [setMax](#setmax)
    * [getMaxlength](#getmaxlength)
    * [setMaxlength](#setmaxlength)
    * [isMultiple](#ismultiple)
    * [setMultiple](#setmultiple)
    * [getPattern](#getpattern)
    * [setPattern](#setpattern)
    * [isRequired](#isrequired)
    * [setRequired](#setrequired)
    * [getAlt](#getalt)
    * [setAlt](#setalt)
    * [isChecked](#ischecked)
    * [isDisabled](#isdisabled)
    * [setDisabled](#setdisabled)
    * [getSize](#getsize)
    * [setSize](#setsize)
    * [getSrc](#getsrc)
    * [setSrc](#setsrc)
    * [getStep](#getstep)
    * [setStep](#setstep)
    * [getWidth](#getwidth)
    * [setWidth](#setwidth)
    * [getHeight](#getheight)
    * [setHeight](#setheight)
    * [sanitizeID](#sanitizeid)
    * [sanitizeName](#sanitizename)
    * [matchElementName](#matchelementname)
    * [extractNames](#extractnames)
    * [extractAncestorName](#extractancestorname)
    * [extractAncestorIndex](#extractancestorindex)
    * [extractGroupNames](#extractgroupnames)
    * [parse](#parse)
    * [reset](#reset)
    * [clearError](#clearerror)
    * [validate](#validate)
    * [setLabel](#setlabel)
    * [getLabel](#getlabel)
    * [setDescription](#setdescription)
    * [getDescription](#getdescription)
    * [getFormElementAttributesAsString](#getformelementattributesasstring)
    * [output](#output)
    * [formatErrorMessageOutput](#formaterrormessageoutput)
    * [isSingle](#issingle)
    * [setSingle](#setsingle)
    * [getIndex](#getindex)
    * [setIndex](#setindex)
    * [setName](#setname-9)
    * [getID](#getid)
    * [getValue](#getvalue)
    * [getDefaultValue](#getdefaultvalue)
    * [setDefaultValue](#setdefaultvalue)
    * [hasParent](#hasparent)
    * [setParentName](#setparentname)
    * [getParentName](#getparentname)
    * [getValidationMethod](#getvalidationmethod)
    * [setValidationMethod](#setvalidationmethod)
    * [getErrorMessage](#geterrormessage)
    * [hasError](#haserror)
    * [setErrorMessage](#seterrormessage)
    * [getName](#getname-11)
* [ClearPageCacheAction](#clearpagecacheaction)
    * [__construct](#__construct-13)
    * [register](#register-9)
    * [remove](#remove-9)
    * [execute](#execute-9)
    * [setName](#setname-10)
    * [getName](#getname-12)
    * [setExecutionLimit](#setexecutionlimit-9)
    * [getExecutionLimit](#getexecutionlimit-9)
    * [getExecutionCount](#getexecutioncount-9)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-9)
    * [onBeforeExecution](#onbeforeexecution-9)
    * [initializeFacadeKey](#initializefacadekey-11)
    * [getFacade](#getfacade-11)
    * [onRegister](#onregister-12)
    * [getFacadeKey](#getfacadekey-11)
* [Command](#command)
    * [initializeFacadeKey](#initializefacadekey-12)
    * [getFacade](#getfacade-12)
    * [onRegister](#onregister-13)
    * [getFacadeKey](#getfacadekey-12)
    * [register](#register-10)
    * [execute](#execute-10)
    * [remove](#remove-10)
    * [setName](#setname-11)
    * [getName](#getname-13)
    * [setExecutionLimit](#setexecutionlimit-10)
    * [getExecutionLimit](#getexecutionlimit-10)
    * [getExecutionCount](#getexecutioncount-10)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-10)
    * [onBeforeExecution](#onbeforeexecution-10)
* [Controller](#controller)
    * [__construct](#__construct-14)
    * [getInstance](#getinstance-2)
    * [registerCommand](#registercommand-1)
    * [removeCommand](#removecommand-1)
    * [getCommand](#getcommand-1)
    * [hasCommand](#hascommand-1)
* [CoreClass](#coreclass)
    * [initializeFacadeKey](#initializefacadekey-13)
    * [getFacade](#getfacade-13)
    * [onRegister](#onregister-14)
    * [getFacadeKey](#getfacadekey-13)
* [ExampleFissileFormGroup](#examplefissileformgroup)
    * [__construct](#__construct-15)
    * [parse](#parse-1)
    * [resetFissions](#resetfissions)
    * [count](#count-2)
    * [findFormElementByElementName](#findformelementbyelementname)
    * [getValueMapByElementName](#getvaluemapbyelementname)
    * [switchToFission](#switchtofission)
    * [formatOutput](#formatoutput-1)
    * [formatHeaderOutput](#formatheaderoutput-1)
    * [formatFooterOutput](#formatfooteroutput-1)
    * [getFormElementByElementName](#getformelementbyelementname)
    * [hasReachedMax](#hasreachedmax)
    * [setSingle](#setsingle-1)
    * [getMaximumFissions](#getmaximumfissions)
    * [setMaximumFissions](#setmaximumfissions)
    * [getMinimumFissions](#getminimumfissions)
    * [setMinimumFissions](#setminimumfissions)
    * [setCurrentValueToFission](#setcurrentvaluetofission)
    * [setValueByFission](#setvaluebyfission)
    * [setFissionsValue](#setfissionsvalue)
    * [getFissionsValue](#getfissionsvalue)
    * [getValueMapAt](#getvaluemapat)
    * [getFissionsValueFlatten](#getfissionsvalueflatten)
    * [getFissionValueAt](#getfissionvalueat)
    * [getErrors](#geterrors)
    * [addFormElement](#addformelement)
    * [removeFormElement](#removeformelement)
    * [findFormElementByName](#findformelementbyname)
    * [formatRootElementName](#formatrootelementname)
    * [formatFormElementOutput](#formatformelementoutput-1)
    * [validate](#validate-1)
    * [reset](#reset-1)
    * [clearErrors](#clearerrors)
    * [getFlatErrors](#getflaterrors)
    * [getFormElements](#getformelements)
    * [setFormElements](#setformelements)
    * [getFormElementByName](#getformelementbyname)
    * [getFormElementByElementID](#getformelementbyelementid)
    * [setValue](#setvalue-1)
    * [getValue](#getvalue-1)
    * [getFlatValue](#getflatvalue)
    * [getNameAsParent](#getnameasparent)
    * [setParentName](#setparentname-1)
    * [setIndex](#setindex-1)
    * [hasError](#haserror-1)
    * [sanitizeID](#sanitizeid-1)
    * [sanitizeName](#sanitizename-1)
    * [matchElementName](#matchelementname-1)
    * [extractNames](#extractnames-1)
    * [extractAncestorName](#extractancestorname-1)
    * [extractAncestorIndex](#extractancestorindex-1)
    * [extractGroupNames](#extractgroupnames-1)
    * [clearError](#clearerror-1)
    * [setLabel](#setlabel-1)
    * [getLabel](#getlabel-1)
    * [setDescription](#setdescription-1)
    * [getDescription](#getdescription-1)
    * [getFormElementAttributes](#getformelementattributes-1)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-1)
    * [output](#output-1)
    * [formatErrorMessageOutput](#formaterrormessageoutput-1)
    * [isSingle](#issingle-1)
    * [getIndex](#getindex-1)
    * [setName](#setname-12)
    * [getID](#getid-1)
    * [getDefaultValue](#getdefaultvalue-1)
    * [setDefaultValue](#setdefaultvalue-1)
    * [hasParent](#hasparent-1)
    * [getParentName](#getparentname-1)
    * [getElementName](#getelementname-1)
    * [getValidationMethod](#getvalidationmethod-1)
    * [setValidationMethod](#setvalidationmethod-1)
    * [getErrorMessage](#geterrormessage-1)
    * [setErrorMessage](#seterrormessage-1)
    * [getName](#getname-14)
* [ExampleFormGroup](#exampleformgroup)
    * [__construct](#__construct-16)
    * [addFormElement](#addformelement-1)
    * [removeFormElement](#removeformelement-1)
    * [findFormElementByName](#findformelementbyname-1)
    * [findFormElementByElementName](#findformelementbyelementname-1)
    * [formatRootElementName](#formatrootelementname-1)
    * [formatHeaderOutput](#formatheaderoutput-2)
    * [formatFooterOutput](#formatfooteroutput-2)
    * [formatFormElementOutput](#formatformelementoutput-2)
    * [validate](#validate-2)
    * [reset](#reset-2)
    * [clearErrors](#clearerrors-1)
    * [getErrors](#geterrors-1)
    * [getFlatErrors](#getflaterrors-1)
    * [getFormElements](#getformelements-1)
    * [setFormElements](#setformelements-1)
    * [getFormElementByName](#getformelementbyname-1)
    * [getValueMapByElementName](#getvaluemapbyelementname-1)
    * [getFormElementByElementName](#getformelementbyelementname-1)
    * [getFormElementByElementID](#getformelementbyelementid-1)
    * [setValue](#setvalue-2)
    * [getValue](#getvalue-2)
    * [getFlatValue](#getflatvalue-1)
    * [getValueMapAt](#getvaluemapat-1)
    * [getNameAsParent](#getnameasparent-1)
    * [setParentName](#setparentname-2)
    * [setIndex](#setindex-2)
    * [hasError](#haserror-2)
    * [sanitizeID](#sanitizeid-2)
    * [sanitizeName](#sanitizename-2)
    * [matchElementName](#matchelementname-2)
    * [extractNames](#extractnames-2)
    * [extractAncestorName](#extractancestorname-2)
    * [extractAncestorIndex](#extractancestorindex-2)
    * [extractGroupNames](#extractgroupnames-2)
    * [parse](#parse-2)
    * [clearError](#clearerror-2)
    * [setLabel](#setlabel-2)
    * [getLabel](#getlabel-2)
    * [setDescription](#setdescription-2)
    * [getDescription](#getdescription-2)
    * [getFormElementAttributes](#getformelementattributes-2)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-2)
    * [output](#output-2)
    * [formatOutput](#formatoutput-2)
    * [formatErrorMessageOutput](#formaterrormessageoutput-2)
    * [isSingle](#issingle-2)
    * [setSingle](#setsingle-2)
    * [getIndex](#getindex-2)
    * [setName](#setname-13)
    * [getID](#getid-2)
    * [getDefaultValue](#getdefaultvalue-2)
    * [setDefaultValue](#setdefaultvalue-2)
    * [hasParent](#hasparent-2)
    * [getParentName](#getparentname-2)
    * [getElementName](#getelementname-2)
    * [getValidationMethod](#getvalidationmethod-2)
    * [setValidationMethod](#setvalidationmethod-2)
    * [getErrorMessage](#geterrormessage-2)
    * [setErrorMessage](#seterrormessage-2)
    * [getName](#getname-15)
    * [validateEmailFormGroup](#validateemailformgroup)
* [ExampleMetaBox](#examplemetabox)
    * [__construct](#__construct-17)
    * [render](#render-2)
    * [filter](#filter)
    * [countFissions](#countfissions)
    * [update](#update)
    * [clear](#clear-1)
    * [getPostTypes](#getposttypes)
    * [getContext](#getcontext)
    * [setContext](#setcontext)
    * [getPriority](#getpriority)
    * [setPriority](#setpriority)
    * [parse](#parse-3)
    * [resetFissions](#resetfissions-1)
    * [count](#count-3)
    * [findFormElementByElementName](#findformelementbyelementname-2)
    * [getValueMapByElementName](#getvaluemapbyelementname-2)
    * [switchToFission](#switchtofission-1)
    * [formatOutput](#formatoutput-3)
    * [formatHeaderOutput](#formatheaderoutput-3)
    * [formatFooterOutput](#formatfooteroutput-3)
    * [getFormElementByElementName](#getformelementbyelementname-2)
    * [hasReachedMax](#hasreachedmax-1)
    * [setSingle](#setsingle-3)
    * [getMaximumFissions](#getmaximumfissions-1)
    * [setMaximumFissions](#setmaximumfissions-1)
    * [getMinimumFissions](#getminimumfissions-1)
    * [setMinimumFissions](#setminimumfissions-1)
    * [setCurrentValueToFission](#setcurrentvaluetofission-1)
    * [setValueByFission](#setvaluebyfission-1)
    * [setFissionsValue](#setfissionsvalue-1)
    * [getFissionsValue](#getfissionsvalue-1)
    * [getValueMapAt](#getvaluemapat-2)
    * [getFissionsValueFlatten](#getfissionsvalueflatten-1)
    * [getFissionValueAt](#getfissionvalueat-1)
    * [getErrors](#geterrors-2)
    * [addFormElement](#addformelement-2)
    * [removeFormElement](#removeformelement-2)
    * [findFormElementByName](#findformelementbyname-2)
    * [formatRootElementName](#formatrootelementname-2)
    * [formatFormElementOutput](#formatformelementoutput-3)
    * [validate](#validate-3)
    * [reset](#reset-3)
    * [clearErrors](#clearerrors-2)
    * [getFlatErrors](#getflaterrors-2)
    * [getFormElements](#getformelements-2)
    * [setFormElements](#setformelements-2)
    * [getFormElementByName](#getformelementbyname-2)
    * [getFormElementByElementID](#getformelementbyelementid-2)
    * [setValue](#setvalue-3)
    * [getValue](#getvalue-3)
    * [getFlatValue](#getflatvalue-2)
    * [getNameAsParent](#getnameasparent-2)
    * [setParentName](#setparentname-3)
    * [setIndex](#setindex-3)
    * [hasError](#haserror-3)
    * [sanitizeID](#sanitizeid-3)
    * [sanitizeName](#sanitizename-3)
    * [matchElementName](#matchelementname-3)
    * [extractNames](#extractnames-3)
    * [extractAncestorName](#extractancestorname-3)
    * [extractAncestorIndex](#extractancestorindex-3)
    * [extractGroupNames](#extractgroupnames-3)
    * [clearError](#clearerror-3)
    * [setLabel](#setlabel-3)
    * [getLabel](#getlabel-3)
    * [setDescription](#setdescription-3)
    * [getDescription](#getdescription-3)
    * [getFormElementAttributes](#getformelementattributes-3)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-3)
    * [output](#output-3)
    * [formatErrorMessageOutput](#formaterrormessageoutput-3)
    * [isSingle](#issingle-3)
    * [getIndex](#getindex-3)
    * [setName](#setname-14)
    * [getID](#getid-3)
    * [getDefaultValue](#getdefaultvalue-3)
    * [setDefaultValue](#setdefaultvalue-3)
    * [hasParent](#hasparent-3)
    * [getParentName](#getparentname-3)
    * [getElementName](#getelementname-3)
    * [getValidationMethod](#getvalidationmethod-3)
    * [setValidationMethod](#setvalidationmethod-3)
    * [getErrorMessage](#geterrormessage-3)
    * [setErrorMessage](#seterrormessage-3)
    * [getName](#getname-16)
* [ExampleSelectorFormGroup](#exampleselectorformgroup)
    * [__construct](#__construct-18)
    * [addFormElement](#addformelement-3)
    * [removeFormElement](#removeformelement-3)
    * [findFormElementByName](#findformelementbyname-3)
    * [findFormElementByElementName](#findformelementbyelementname-3)
    * [formatRootElementName](#formatrootelementname-3)
    * [formatHeaderOutput](#formatheaderoutput-4)
    * [formatFooterOutput](#formatfooteroutput-4)
    * [formatFormElementOutput](#formatformelementoutput-4)
    * [validate](#validate-4)
    * [reset](#reset-4)
    * [clearErrors](#clearerrors-3)
    * [getErrors](#geterrors-3)
    * [getFlatErrors](#getflaterrors-3)
    * [getFormElements](#getformelements-3)
    * [setFormElements](#setformelements-3)
    * [getFormElementByName](#getformelementbyname-3)
    * [getValueMapByElementName](#getvaluemapbyelementname-3)
    * [getFormElementByElementName](#getformelementbyelementname-3)
    * [getFormElementByElementID](#getformelementbyelementid-3)
    * [setValue](#setvalue-4)
    * [getValue](#getvalue-4)
    * [getFlatValue](#getflatvalue-3)
    * [getValueMapAt](#getvaluemapat-3)
    * [getNameAsParent](#getnameasparent-3)
    * [setParentName](#setparentname-4)
    * [setIndex](#setindex-4)
    * [hasError](#haserror-4)
    * [sanitizeID](#sanitizeid-4)
    * [sanitizeName](#sanitizename-4)
    * [matchElementName](#matchelementname-4)
    * [extractNames](#extractnames-4)
    * [extractAncestorName](#extractancestorname-4)
    * [extractAncestorIndex](#extractancestorindex-4)
    * [extractGroupNames](#extractgroupnames-4)
    * [parse](#parse-4)
    * [clearError](#clearerror-4)
    * [setLabel](#setlabel-4)
    * [getLabel](#getlabel-4)
    * [setDescription](#setdescription-4)
    * [getDescription](#getdescription-4)
    * [getFormElementAttributes](#getformelementattributes-4)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-4)
    * [output](#output-4)
    * [formatOutput](#formatoutput-4)
    * [formatErrorMessageOutput](#formaterrormessageoutput-4)
    * [isSingle](#issingle-4)
    * [setSingle](#setsingle-4)
    * [getIndex](#getindex-4)
    * [setName](#setname-15)
    * [getID](#getid-4)
    * [getDefaultValue](#getdefaultvalue-4)
    * [setDefaultValue](#setdefaultvalue-4)
    * [hasParent](#hasparent-4)
    * [getParentName](#getparentname-4)
    * [getElementName](#getelementname-4)
    * [getValidationMethod](#getvalidationmethod-4)
    * [setValidationMethod](#setvalidationmethod-4)
    * [getErrorMessage](#geterrormessage-4)
    * [setErrorMessage](#seterrormessage-4)
    * [getName](#getname-17)
* [ExampleSettings](#examplesettings)
    * [__construct](#__construct-19)
    * [register](#register-11)
    * [sanitize](#sanitize)
    * [render](#render-3)
    * [renderField](#renderfield)
    * [getPageName](#getpagename)
    * [setPageName](#setpagename)
    * [isAutoload](#isautoload)
    * [setAutoload](#setautoload)
    * [getSectionName](#getsectionname)
    * [getGroupName](#getgroupname)
    * [parse](#parse-5)
    * [resetFissions](#resetfissions-2)
    * [count](#count-4)
    * [findFormElementByElementName](#findformelementbyelementname-4)
    * [getValueMapByElementName](#getvaluemapbyelementname-4)
    * [switchToFission](#switchtofission-2)
    * [formatOutput](#formatoutput-5)
    * [formatHeaderOutput](#formatheaderoutput-5)
    * [formatFooterOutput](#formatfooteroutput-5)
    * [getFormElementByElementName](#getformelementbyelementname-4)
    * [hasReachedMax](#hasreachedmax-2)
    * [setSingle](#setsingle-5)
    * [getMaximumFissions](#getmaximumfissions-2)
    * [setMaximumFissions](#setmaximumfissions-2)
    * [getMinimumFissions](#getminimumfissions-2)
    * [setMinimumFissions](#setminimumfissions-2)
    * [setCurrentValueToFission](#setcurrentvaluetofission-2)
    * [setValueByFission](#setvaluebyfission-2)
    * [setFissionsValue](#setfissionsvalue-2)
    * [getFissionsValue](#getfissionsvalue-2)
    * [getValueMapAt](#getvaluemapat-4)
    * [getFissionsValueFlatten](#getfissionsvalueflatten-2)
    * [getFissionValueAt](#getfissionvalueat-2)
    * [getErrors](#geterrors-4)
    * [addFormElement](#addformelement-4)
    * [removeFormElement](#removeformelement-4)
    * [findFormElementByName](#findformelementbyname-4)
    * [formatRootElementName](#formatrootelementname-4)
    * [formatFormElementOutput](#formatformelementoutput-5)
    * [validate](#validate-5)
    * [reset](#reset-5)
    * [clearErrors](#clearerrors-4)
    * [getFlatErrors](#getflaterrors-4)
    * [getFormElements](#getformelements-4)
    * [setFormElements](#setformelements-4)
    * [getFormElementByName](#getformelementbyname-4)
    * [getFormElementByElementID](#getformelementbyelementid-4)
    * [setValue](#setvalue-5)
    * [getValue](#getvalue-5)
    * [getFlatValue](#getflatvalue-4)
    * [getNameAsParent](#getnameasparent-4)
    * [setParentName](#setparentname-5)
    * [setIndex](#setindex-5)
    * [hasError](#haserror-5)
    * [sanitizeID](#sanitizeid-5)
    * [sanitizeName](#sanitizename-5)
    * [matchElementName](#matchelementname-5)
    * [extractNames](#extractnames-5)
    * [extractAncestorName](#extractancestorname-5)
    * [extractAncestorIndex](#extractancestorindex-5)
    * [extractGroupNames](#extractgroupnames-5)
    * [clearError](#clearerror-5)
    * [setLabel](#setlabel-5)
    * [getLabel](#getlabel-5)
    * [setDescription](#setdescription-5)
    * [getDescription](#getdescription-5)
    * [getFormElementAttributes](#getformelementattributes-5)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-5)
    * [output](#output-5)
    * [formatErrorMessageOutput](#formaterrormessageoutput-5)
    * [isSingle](#issingle-5)
    * [getIndex](#getindex-5)
    * [setName](#setname-16)
    * [getID](#getid-5)
    * [getDefaultValue](#getdefaultvalue-5)
    * [setDefaultValue](#setdefaultvalue-5)
    * [hasParent](#hasparent-5)
    * [getParentName](#getparentname-5)
    * [getElementName](#getelementname-5)
    * [getValidationMethod](#getvalidationmethod-5)
    * [setValidationMethod](#setvalidationmethod-5)
    * [getErrorMessage](#geterrormessage-5)
    * [setErrorMessage](#seterrormessage-5)
    * [getName](#getname-18)
* [ExampleTaxonomy](#exampletaxonomy)
    * [__construct](#__construct-20)
    * [wp_register](#wp_register)
    * [wp_render](#wp_render)
    * [wp_filter_manage_columns](#wp_filter_manage_columns)
    * [wp_action_manage_custom_column](#wp_action_manage_custom_column)
    * [addColumn](#addcolumn)
    * [getColumn](#getcolumn)
    * [getObjectTypes](#getobjecttypes)
    * [setObjectTypes](#setobjecttypes)
    * [getArgs](#getargs)
    * [setArgs](#setargs)
    * [setArg](#setarg)
    * [getArg](#getarg)
    * [getName](#getname-19)
    * [setName](#setname-17)
* [ExceptionModule](#exceptionmodule)
    * [activate](#activate)
    * [getInstance](#getinstance-3)
* [ExceptionModuleFacade](#exceptionmodulefacade)
    * [__construct](#__construct-21)
    * [prepController](#prepcontroller-1)
    * [registerModule](#registermodule-1)
    * [getInstance](#getinstance-4)
    * [render](#render-4)
    * [isViewComponent](#isviewcomponent-1)
    * [getViewComponentRealpath](#getviewcomponentrealpath-1)
    * [registerCommand](#registercommand-2)
    * [getCommand](#getcommand-2)
    * [removeCommand](#removecommand-2)
    * [hasCommand](#hascommand-2)
    * [registerProxy](#registerproxy-1)
    * [hasProxy](#hasproxy-1)
    * [getProxy](#getproxy-2)
    * [getKey](#getkey-1)
    * [setURL](#seturl-1)
    * [getURL](#geturl-1)
    * [setRoot](#setroot-1)
    * [getRoot](#getroot-1)
    * [onRegister](#onregister-15)
    * [getCacheDriver](#getcachedriver-2)
    * [setCacheDriver](#setcachedriver-1)
    * [executeShutdown](#executeshutdown)
    * [executeException](#executeexception)
    * [executeError](#executeerror)
    * [renderException](#renderexception)
* [Facade](#facade)
    * [__construct](#__construct-22)
    * [registerModule](#registermodule-2)
    * [getInstance](#getinstance-5)
    * [render](#render-5)
    * [isViewComponent](#isviewcomponent-2)
    * [getViewComponentRealpath](#getviewcomponentrealpath-2)
    * [registerCommand](#registercommand-3)
    * [getCommand](#getcommand-3)
    * [removeCommand](#removecommand-3)
    * [hasCommand](#hascommand-3)
    * [registerProxy](#registerproxy-2)
    * [hasProxy](#hasproxy-2)
    * [getProxy](#getproxy-3)
    * [getKey](#getkey-2)
    * [setURL](#seturl-2)
    * [getURL](#geturl-2)
    * [setRoot](#setroot-2)
    * [getRoot](#getroot-2)
    * [onRegister](#onregister-16)
    * [getCacheDriver](#getcachedriver-3)
    * [setCacheDriver](#setcachedriver-2)
* [FileUtil](#fileutil)
    * [listFiles](#listfiles)
    * [removeDirectoryRecursively](#removedirectoryrecursively)
    * [sanitizePath](#sanitizepath)
* [FilterCommand](#filtercommand)
    * [__construct](#__construct-23)
    * [register](#register-12)
    * [remove](#remove-11)
    * [execute](#execute-11)
    * [setName](#setname-18)
    * [getName](#getname-20)
    * [setExecutionLimit](#setexecutionlimit-11)
    * [getExecutionLimit](#getexecutionlimit-11)
    * [getExecutionCount](#getexecutioncount-11)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-11)
    * [onBeforeExecution](#onbeforeexecution-11)
    * [initializeFacadeKey](#initializefacadekey-14)
    * [getFacade](#getfacade-14)
    * [onRegister](#onregister-17)
    * [getFacadeKey](#getfacadekey-14)
* [FissileFormGroup](#fissileformgroup)
    * [__construct](#__construct-24)
    * [addFormElement](#addformelement-5)
    * [removeFormElement](#removeformelement-5)
    * [findFormElementByName](#findformelementbyname-5)
    * [findFormElementByElementName](#findformelementbyelementname-5)
    * [formatRootElementName](#formatrootelementname-5)
    * [formatHeaderOutput](#formatheaderoutput-6)
    * [formatFooterOutput](#formatfooteroutput-6)
    * [formatFormElementOutput](#formatformelementoutput-6)
    * [validate](#validate-6)
    * [reset](#reset-6)
    * [clearErrors](#clearerrors-5)
    * [getErrors](#geterrors-5)
    * [getFlatErrors](#getflaterrors-5)
    * [getFormElements](#getformelements-5)
    * [setFormElements](#setformelements-5)
    * [getFormElementByName](#getformelementbyname-5)
    * [getValueMapByElementName](#getvaluemapbyelementname-5)
    * [getFormElementByElementName](#getformelementbyelementname-5)
    * [getFormElementByElementID](#getformelementbyelementid-5)
    * [setValue](#setvalue-6)
    * [getValue](#getvalue-6)
    * [getFlatValue](#getflatvalue-5)
    * [getValueMapAt](#getvaluemapat-5)
    * [getNameAsParent](#getnameasparent-5)
    * [setParentName](#setparentname-6)
    * [setIndex](#setindex-6)
    * [hasError](#haserror-6)
    * [sanitizeID](#sanitizeid-6)
    * [sanitizeName](#sanitizename-6)
    * [matchElementName](#matchelementname-6)
    * [extractNames](#extractnames-6)
    * [extractAncestorName](#extractancestorname-6)
    * [extractAncestorIndex](#extractancestorindex-6)
    * [extractGroupNames](#extractgroupnames-6)
    * [parse](#parse-6)
    * [clearError](#clearerror-6)
    * [setLabel](#setlabel-6)
    * [getLabel](#getlabel-6)
    * [setDescription](#setdescription-6)
    * [getDescription](#getdescription-6)
    * [getFormElementAttributes](#getformelementattributes-6)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-6)
    * [output](#output-6)
    * [formatOutput](#formatoutput-6)
    * [formatErrorMessageOutput](#formaterrormessageoutput-6)
    * [isSingle](#issingle-6)
    * [setSingle](#setsingle-6)
    * [getIndex](#getindex-6)
    * [setName](#setname-19)
    * [getID](#getid-6)
    * [getDefaultValue](#getdefaultvalue-6)
    * [setDefaultValue](#setdefaultvalue-6)
    * [hasParent](#hasparent-6)
    * [getParentName](#getparentname-6)
    * [getElementName](#getelementname-6)
    * [getValidationMethod](#getvalidationmethod-6)
    * [setValidationMethod](#setvalidationmethod-6)
    * [getErrorMessage](#geterrormessage-6)
    * [setErrorMessage](#seterrormessage-6)
    * [getName](#getname-21)
    * [resetFissions](#resetfissions-3)
    * [count](#count-5)
    * [switchToFission](#switchtofission-3)
    * [hasReachedMax](#hasreachedmax-3)
    * [getMaximumFissions](#getmaximumfissions-3)
    * [setMaximumFissions](#setmaximumfissions-3)
    * [getMinimumFissions](#getminimumfissions-3)
    * [setMinimumFissions](#setminimumfissions-3)
    * [setCurrentValueToFission](#setcurrentvaluetofission-3)
    * [setValueByFission](#setvaluebyfission-3)
    * [setFissionsValue](#setfissionsvalue-3)
    * [getFissionsValue](#getfissionsvalue-3)
    * [getFissionsValueFlatten](#getfissionsvalueflatten-3)
    * [getFissionValueAt](#getfissionvalueat-3)
* [FormElement](#formelement)
    * [__construct](#__construct-25)
    * [getName](#getname-22)
    * [setName](#setname-20)
    * [sanitizeID](#sanitizeid-7)
    * [sanitizeName](#sanitizename-7)
    * [matchElementName](#matchelementname-7)
    * [extractNames](#extractnames-7)
    * [extractAncestorName](#extractancestorname-7)
    * [extractAncestorIndex](#extractancestorindex-7)
    * [extractGroupNames](#extractgroupnames-7)
    * [parse](#parse-7)
    * [reset](#reset-7)
    * [clearError](#clearerror-7)
    * [validate](#validate-7)
    * [setLabel](#setlabel-7)
    * [getLabel](#getlabel-7)
    * [setDescription](#setdescription-7)
    * [getDescription](#getdescription-7)
    * [getFormElementAttributes](#getformelementattributes-7)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-7)
    * [output](#output-7)
    * [formatOutput](#formatoutput-7)
    * [formatHeaderOutput](#formatheaderoutput-7)
    * [formatFooterOutput](#formatfooteroutput-7)
    * [formatErrorMessageOutput](#formaterrormessageoutput-7)
    * [formatFormElementOutput](#formatformelementoutput-7)
    * [isSingle](#issingle-7)
    * [setSingle](#setsingle-7)
    * [getIndex](#getindex-7)
    * [setIndex](#setindex-7)
    * [getID](#getid-7)
    * [setValue](#setvalue-7)
    * [getValue](#getvalue-7)
    * [getDefaultValue](#getdefaultvalue-7)
    * [setDefaultValue](#setdefaultvalue-7)
    * [hasParent](#hasparent-7)
    * [setParentName](#setparentname-7)
    * [getParentName](#getparentname-7)
    * [getElementName](#getelementname-7)
    * [getValidationMethod](#getvalidationmethod-7)
    * [setValidationMethod](#setvalidationmethod-7)
    * [getErrorMessage](#geterrormessage-7)
    * [hasError](#haserror-7)
    * [setErrorMessage](#seterrormessage-7)
* [FormGroup](#formgroup)
    * [__construct](#__construct-26)
    * [sanitizeID](#sanitizeid-8)
    * [sanitizeName](#sanitizename-8)
    * [matchElementName](#matchelementname-8)
    * [extractNames](#extractnames-8)
    * [extractAncestorName](#extractancestorname-8)
    * [extractAncestorIndex](#extractancestorindex-8)
    * [extractGroupNames](#extractgroupnames-8)
    * [parse](#parse-8)
    * [reset](#reset-8)
    * [clearError](#clearerror-8)
    * [validate](#validate-8)
    * [setLabel](#setlabel-8)
    * [getLabel](#getlabel-8)
    * [setDescription](#setdescription-8)
    * [getDescription](#getdescription-8)
    * [getFormElementAttributes](#getformelementattributes-8)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-8)
    * [output](#output-8)
    * [formatOutput](#formatoutput-8)
    * [formatHeaderOutput](#formatheaderoutput-8)
    * [formatFooterOutput](#formatfooteroutput-8)
    * [formatErrorMessageOutput](#formaterrormessageoutput-8)
    * [formatFormElementOutput](#formatformelementoutput-8)
    * [isSingle](#issingle-8)
    * [setSingle](#setsingle-8)
    * [getIndex](#getindex-8)
    * [setIndex](#setindex-8)
    * [setName](#setname-21)
    * [getID](#getid-8)
    * [setValue](#setvalue-8)
    * [getValue](#getvalue-8)
    * [getDefaultValue](#getdefaultvalue-8)
    * [setDefaultValue](#setdefaultvalue-8)
    * [hasParent](#hasparent-8)
    * [setParentName](#setparentname-8)
    * [getParentName](#getparentname-8)
    * [getElementName](#getelementname-8)
    * [getValidationMethod](#getvalidationmethod-8)
    * [setValidationMethod](#setvalidationmethod-8)
    * [getErrorMessage](#geterrormessage-8)
    * [hasError](#haserror-8)
    * [setErrorMessage](#seterrormessage-8)
    * [getName](#getname-23)
    * [addFormElement](#addformelement-6)
    * [removeFormElement](#removeformelement-6)
    * [findFormElementByName](#findformelementbyname-6)
    * [findFormElementByElementName](#findformelementbyelementname-6)
    * [formatRootElementName](#formatrootelementname-6)
    * [clearErrors](#clearerrors-6)
    * [getErrors](#geterrors-6)
    * [getFlatErrors](#getflaterrors-6)
    * [getFormElements](#getformelements-6)
    * [setFormElements](#setformelements-6)
    * [getFormElementByName](#getformelementbyname-6)
    * [getValueMapByElementName](#getvaluemapbyelementname-6)
    * [getFormElementByElementName](#getformelementbyelementname-6)
    * [getFormElementByElementID](#getformelementbyelementid-6)
    * [getFlatValue](#getflatvalue-6)
    * [getValueMapAt](#getvaluemapat-6)
    * [getNameAsParent](#getnameasparent-6)
* [FormInput](#forminput)
    * [__construct](#__construct-27)
    * [sanitizeID](#sanitizeid-9)
    * [sanitizeName](#sanitizename-9)
    * [matchElementName](#matchelementname-9)
    * [extractNames](#extractnames-9)
    * [extractAncestorName](#extractancestorname-9)
    * [extractAncestorIndex](#extractancestorindex-9)
    * [extractGroupNames](#extractgroupnames-9)
    * [parse](#parse-9)
    * [reset](#reset-9)
    * [clearError](#clearerror-9)
    * [validate](#validate-9)
    * [setLabel](#setlabel-9)
    * [getLabel](#getlabel-9)
    * [setDescription](#setdescription-9)
    * [getDescription](#getdescription-9)
    * [getFormElementAttributes](#getformelementattributes-9)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-9)
    * [output](#output-9)
    * [formatOutput](#formatoutput-9)
    * [formatHeaderOutput](#formatheaderoutput-9)
    * [formatFooterOutput](#formatfooteroutput-9)
    * [formatErrorMessageOutput](#formaterrormessageoutput-9)
    * [formatFormElementOutput](#formatformelementoutput-9)
    * [isSingle](#issingle-9)
    * [setSingle](#setsingle-9)
    * [getIndex](#getindex-9)
    * [setIndex](#setindex-9)
    * [setName](#setname-22)
    * [getID](#getid-9)
    * [setValue](#setvalue-9)
    * [getValue](#getvalue-9)
    * [getDefaultValue](#getdefaultvalue-9)
    * [setDefaultValue](#setdefaultvalue-9)
    * [hasParent](#hasparent-9)
    * [setParentName](#setparentname-9)
    * [getParentName](#getparentname-9)
    * [getElementName](#getelementname-9)
    * [getValidationMethod](#getvalidationmethod-9)
    * [setValidationMethod](#setvalidationmethod-9)
    * [getErrorMessage](#geterrormessage-9)
    * [hasError](#haserror-9)
    * [setErrorMessage](#seterrormessage-9)
    * [getName](#getname-24)
    * [getType](#gettype-1)
    * [setType](#settype-1)
    * [isReadOnly](#isreadonly-1)
    * [setReadOnly](#setreadonly-1)
    * [getPlaceholder](#getplaceholder-1)
    * [setPlaceholder](#setplaceholder-1)
    * [getAccept](#getaccept-1)
    * [setAccept](#setaccept-1)
    * [isAutocomplete](#isautocomplete-1)
    * [setAutocomplete](#setautocomplete-1)
    * [getSubmittedFile](#getsubmittedfile-1)
    * [isAutofocus](#isautofocus-1)
    * [setAutofocus](#setautofocus-1)
    * [getMin](#getmin-1)
    * [setMin](#setmin-1)
    * [getMax](#getmax-1)
    * [setMax](#setmax-1)
    * [getMaxlength](#getmaxlength-1)
    * [setMaxlength](#setmaxlength-1)
    * [isMultiple](#ismultiple-1)
    * [setMultiple](#setmultiple-1)
    * [getPattern](#getpattern-1)
    * [setPattern](#setpattern-1)
    * [isRequired](#isrequired-1)
    * [setRequired](#setrequired-1)
    * [getAlt](#getalt-1)
    * [setAlt](#setalt-1)
    * [isChecked](#ischecked-1)
    * [isDisabled](#isdisabled-1)
    * [setDisabled](#setdisabled-1)
    * [getSize](#getsize-1)
    * [setSize](#setsize-1)
    * [getSrc](#getsrc-1)
    * [setSrc](#setsrc-1)
    * [getStep](#getstep-1)
    * [setStep](#setstep-1)
    * [getWidth](#getwidth-1)
    * [setWidth](#setwidth-1)
    * [getHeight](#getheight-1)
    * [setHeight](#setheight-1)
* [FormInputAddon](#forminputaddon)
    * [__construct](#__construct-28)
    * [sanitizeID](#sanitizeid-10)
    * [sanitizeName](#sanitizename-10)
    * [matchElementName](#matchelementname-10)
    * [extractNames](#extractnames-10)
    * [extractAncestorName](#extractancestorname-10)
    * [extractAncestorIndex](#extractancestorindex-10)
    * [extractGroupNames](#extractgroupnames-10)
    * [parse](#parse-10)
    * [reset](#reset-10)
    * [clearError](#clearerror-10)
    * [validate](#validate-10)
    * [setLabel](#setlabel-10)
    * [getLabel](#getlabel-10)
    * [setDescription](#setdescription-10)
    * [getDescription](#getdescription-10)
    * [getFormElementAttributes](#getformelementattributes-10)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-10)
    * [output](#output-10)
    * [formatOutput](#formatoutput-10)
    * [formatHeaderOutput](#formatheaderoutput-10)
    * [formatFooterOutput](#formatfooteroutput-10)
    * [formatErrorMessageOutput](#formaterrormessageoutput-10)
    * [formatFormElementOutput](#formatformelementoutput-10)
    * [isSingle](#issingle-10)
    * [setSingle](#setsingle-10)
    * [getIndex](#getindex-10)
    * [setIndex](#setindex-10)
    * [setName](#setname-23)
    * [getID](#getid-10)
    * [setValue](#setvalue-10)
    * [getValue](#getvalue-10)
    * [getDefaultValue](#getdefaultvalue-10)
    * [setDefaultValue](#setdefaultvalue-10)
    * [hasParent](#hasparent-10)
    * [setParentName](#setparentname-10)
    * [getParentName](#getparentname-10)
    * [getElementName](#getelementname-10)
    * [getValidationMethod](#getvalidationmethod-10)
    * [setValidationMethod](#setvalidationmethod-10)
    * [getErrorMessage](#geterrormessage-10)
    * [hasError](#haserror-10)
    * [setErrorMessage](#seterrormessage-10)
    * [getName](#getname-25)
* [FormInputGroup](#forminputgroup)
    * [__construct](#__construct-29)
    * [addFormElement](#addformelement-7)
    * [removeFormElement](#removeformelement-7)
    * [findFormElementByName](#findformelementbyname-7)
    * [findFormElementByElementName](#findformelementbyelementname-7)
    * [formatRootElementName](#formatrootelementname-7)
    * [formatHeaderOutput](#formatheaderoutput-11)
    * [formatFooterOutput](#formatfooteroutput-11)
    * [formatFormElementOutput](#formatformelementoutput-11)
    * [validate](#validate-11)
    * [reset](#reset-11)
    * [clearErrors](#clearerrors-7)
    * [getErrors](#geterrors-7)
    * [getFlatErrors](#getflaterrors-7)
    * [getFormElements](#getformelements-7)
    * [setFormElements](#setformelements-7)
    * [getFormElementByName](#getformelementbyname-7)
    * [getValueMapByElementName](#getvaluemapbyelementname-7)
    * [getFormElementByElementName](#getformelementbyelementname-7)
    * [getFormElementByElementID](#getformelementbyelementid-7)
    * [setValue](#setvalue-11)
    * [getValue](#getvalue-11)
    * [getFlatValue](#getflatvalue-7)
    * [getValueMapAt](#getvaluemapat-7)
    * [getNameAsParent](#getnameasparent-7)
    * [setParentName](#setparentname-11)
    * [setIndex](#setindex-11)
    * [hasError](#haserror-11)
    * [sanitizeID](#sanitizeid-11)
    * [sanitizeName](#sanitizename-11)
    * [matchElementName](#matchelementname-11)
    * [extractNames](#extractnames-11)
    * [extractAncestorName](#extractancestorname-11)
    * [extractAncestorIndex](#extractancestorindex-11)
    * [extractGroupNames](#extractgroupnames-11)
    * [parse](#parse-11)
    * [clearError](#clearerror-11)
    * [setLabel](#setlabel-11)
    * [getLabel](#getlabel-11)
    * [setDescription](#setdescription-11)
    * [getDescription](#getdescription-11)
    * [getFormElementAttributes](#getformelementattributes-11)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-11)
    * [output](#output-11)
    * [formatOutput](#formatoutput-11)
    * [formatErrorMessageOutput](#formaterrormessageoutput-11)
    * [isSingle](#issingle-11)
    * [setSingle](#setsingle-11)
    * [getIndex](#getindex-11)
    * [setName](#setname-24)
    * [getID](#getid-11)
    * [getDefaultValue](#getdefaultvalue-11)
    * [setDefaultValue](#setdefaultvalue-11)
    * [hasParent](#hasparent-11)
    * [getParentName](#getparentname-11)
    * [getElementName](#getelementname-11)
    * [getValidationMethod](#getvalidationmethod-11)
    * [setValidationMethod](#setvalidationmethod-11)
    * [getErrorMessage](#geterrormessage-11)
    * [setErrorMessage](#seterrormessage-11)
    * [getName](#getname-26)
* [GetPostMetadataFilter](#getpostmetadatafilter)
    * [register](#register-13)
    * [remove](#remove-12)
    * [__construct](#__construct-30)
    * [execute](#execute-12)
    * [setName](#setname-25)
    * [getName](#getname-27)
    * [setExecutionLimit](#setexecutionlimit-12)
    * [getExecutionLimit](#getexecutionlimit-12)
    * [getExecutionCount](#getexecutioncount-12)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-12)
    * [onBeforeExecution](#onbeforeexecution-12)
    * [initializeFacadeKey](#initializefacadekey-15)
    * [getFacade](#getfacade-15)
    * [onRegister](#onregister-18)
    * [getFacadeKey](#getfacadekey-15)
* [ImageSizeModule](#imagesizemodule)
    * [add](#add-2)
    * [getProxy](#getproxy-4)
    * [getFacade](#getfacade-16)
* [ImageSizeModuleFacade](#imagesizemodulefacade)
    * [__construct](#__construct-31)
    * [registerModule](#registermodule-3)
    * [getInstance](#getinstance-6)
    * [render](#render-6)
    * [isViewComponent](#isviewcomponent-3)
    * [getViewComponentRealpath](#getviewcomponentrealpath-3)
    * [registerCommand](#registercommand-4)
    * [getCommand](#getcommand-4)
    * [removeCommand](#removecommand-4)
    * [hasCommand](#hascommand-4)
    * [registerProxy](#registerproxy-3)
    * [hasProxy](#hasproxy-3)
    * [getProxy](#getproxy-5)
    * [getKey](#getkey-3)
    * [setURL](#seturl-3)
    * [getURL](#geturl-3)
    * [setRoot](#setroot-3)
    * [getRoot](#getroot-3)
    * [onRegister](#onregister-19)
    * [getCacheDriver](#getcachedriver-4)
    * [setCacheDriver](#setcachedriver-3)
* [ImageSizeNamesChooseFilter](#imagesizenameschoosefilter)
    * [register](#register-14)
    * [remove](#remove-13)
    * [__construct](#__construct-32)
    * [execute](#execute-13)
    * [setName](#setname-26)
    * [getName](#getname-28)
    * [setExecutionLimit](#setexecutionlimit-13)
    * [getExecutionLimit](#getexecutionlimit-13)
    * [getExecutionCount](#getexecutioncount-13)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-13)
    * [onBeforeExecution](#onbeforeexecution-13)
    * [initializeFacadeKey](#initializefacadekey-16)
    * [getFacade](#getfacade-17)
    * [onRegister](#onregister-20)
    * [getFacadeKey](#getfacadekey-16)
* [ImageSizeProxy](#imagesizeproxy)
    * [__construct](#__construct-33)
    * [onRegister](#onregister-21)
    * [add](#add-3)
    * [delete](#delete-2)
    * [has](#has-2)
    * [count](#count-6)
    * [get](#get-2)
    * [getMap](#getmap-2)
    * [getName](#getname-29)
    * [initializeFacadeKey](#initializefacadekey-17)
    * [getFacade](#getfacade-18)
    * [getFacadeKey](#getfacadekey-17)
* [ImageSizeVO](#imagesizevo)
    * [__construct](#__construct-34)
    * [getName](#getname-30)
    * [setName](#setname-27)
    * [setTitle](#settitle)
    * [getTitle](#gettitle)
    * [setWidth](#setwidth-2)
    * [getWidth](#getwidth-2)
    * [setHeight](#setheight-2)
    * [getHeight](#getheight-2)
    * [setCrop](#setcrop)
    * [getCrop](#getcrop)
* [LinkUtil](#linkutil)
    * [isVideoLink](#isvideolink)
    * [getYouTubeID](#getyoutubeid)
    * [isVimeo](#isvimeo)
    * [getVimeoID](#getvimeoid)
* [LocalStorageCacheDriver](#localstoragecachedriver)
    * [formatPath](#formatpath)
    * [formatCache](#formatcache)
    * [readCacheFromFile](#readcachefromfile)
    * [set](#set)
    * [get](#get-3)
    * [getGroup](#getgroup)
    * [delete](#delete-3)
    * [deleteGroup](#deletegroup)
    * [setFacadeKey](#setfacadekey)
    * [getFacadeKey](#getfacadekey-18)
    * [getFacade](#getfacade-19)
* [LogModule](#logmodule)
    * [add](#add-4)
    * [print_r](#print_r)
    * [clear](#clear-2)
    * [getInstance](#getinstance-7)
    * [getProxy](#getproxy-6)
* [LogModuleFacade](#logmodulefacade)
    * [__construct](#__construct-35)
    * [registerModule](#registermodule-4)
    * [getInstance](#getinstance-8)
    * [render](#render-7)
    * [isViewComponent](#isviewcomponent-4)
    * [getViewComponentRealpath](#getviewcomponentrealpath-4)
    * [registerCommand](#registercommand-5)
    * [getCommand](#getcommand-5)
    * [removeCommand](#removecommand-5)
    * [hasCommand](#hascommand-5)
    * [registerProxy](#registerproxy-4)
    * [hasProxy](#hasproxy-4)
    * [getProxy](#getproxy-7)
    * [getKey](#getkey-4)
    * [setURL](#seturl-4)
    * [getURL](#geturl-4)
    * [setRoot](#setroot-4)
    * [getRoot](#getroot-4)
    * [onRegister](#onregister-22)
    * [getCacheDriver](#getcachedriver-5)
    * [setCacheDriver](#setcachedriver-4)
* [LogProxy](#logproxy)
    * [__construct](#__construct-36)
    * [onRegister](#onregister-23)
    * [add](#add-5)
    * [delete](#delete-4)
    * [has](#has-3)
    * [count](#count-7)
    * [get](#get-4)
    * [getMap](#getmap-3)
    * [getName](#getname-31)
    * [initializeFacadeKey](#initializefacadekey-18)
    * [getFacade](#getfacade-20)
    * [getFacadeKey](#getfacadekey-19)
    * [getLogFileByTimestamp](#getlogfilebytimestamp)
    * [getLogFilePath](#getlogfilepath)
    * [getLogPath](#getlogpath)
* [MetaBox](#metabox)
    * [__construct](#__construct-37)
    * [parse](#parse-12)
    * [resetFissions](#resetfissions-4)
    * [count](#count-8)
    * [findFormElementByElementName](#findformelementbyelementname-8)
    * [getValueMapByElementName](#getvaluemapbyelementname-8)
    * [switchToFission](#switchtofission-4)
    * [formatOutput](#formatoutput-12)
    * [formatHeaderOutput](#formatheaderoutput-12)
    * [formatFooterOutput](#formatfooteroutput-12)
    * [getFormElementByElementName](#getformelementbyelementname-8)
    * [hasReachedMax](#hasreachedmax-4)
    * [setSingle](#setsingle-12)
    * [getMaximumFissions](#getmaximumfissions-4)
    * [setMaximumFissions](#setmaximumfissions-4)
    * [getMinimumFissions](#getminimumfissions-4)
    * [setMinimumFissions](#setminimumfissions-4)
    * [setCurrentValueToFission](#setcurrentvaluetofission-4)
    * [setValueByFission](#setvaluebyfission-4)
    * [setFissionsValue](#setfissionsvalue-4)
    * [getFissionsValue](#getfissionsvalue-4)
    * [getValueMapAt](#getvaluemapat-8)
    * [getFissionsValueFlatten](#getfissionsvalueflatten-4)
    * [getFissionValueAt](#getfissionvalueat-4)
    * [getErrors](#geterrors-8)
    * [addFormElement](#addformelement-8)
    * [removeFormElement](#removeformelement-8)
    * [findFormElementByName](#findformelementbyname-8)
    * [formatRootElementName](#formatrootelementname-8)
    * [formatFormElementOutput](#formatformelementoutput-12)
    * [validate](#validate-12)
    * [reset](#reset-12)
    * [clearErrors](#clearerrors-8)
    * [getFlatErrors](#getflaterrors-8)
    * [getFormElements](#getformelements-8)
    * [setFormElements](#setformelements-8)
    * [getFormElementByName](#getformelementbyname-8)
    * [getFormElementByElementID](#getformelementbyelementid-8)
    * [setValue](#setvalue-12)
    * [getValue](#getvalue-12)
    * [getFlatValue](#getflatvalue-8)
    * [getNameAsParent](#getnameasparent-8)
    * [setParentName](#setparentname-12)
    * [setIndex](#setindex-12)
    * [hasError](#haserror-12)
    * [sanitizeID](#sanitizeid-12)
    * [sanitizeName](#sanitizename-12)
    * [matchElementName](#matchelementname-12)
    * [extractNames](#extractnames-12)
    * [extractAncestorName](#extractancestorname-12)
    * [extractAncestorIndex](#extractancestorindex-12)
    * [extractGroupNames](#extractgroupnames-12)
    * [clearError](#clearerror-12)
    * [setLabel](#setlabel-12)
    * [getLabel](#getlabel-12)
    * [setDescription](#setdescription-12)
    * [getDescription](#getdescription-12)
    * [getFormElementAttributes](#getformelementattributes-12)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-12)
    * [output](#output-12)
    * [formatErrorMessageOutput](#formaterrormessageoutput-12)
    * [isSingle](#issingle-12)
    * [getIndex](#getindex-12)
    * [setName](#setname-28)
    * [getID](#getid-12)
    * [getDefaultValue](#getdefaultvalue-12)
    * [setDefaultValue](#setdefaultvalue-12)
    * [hasParent](#hasparent-12)
    * [getParentName](#getparentname-12)
    * [getElementName](#getelementname-12)
    * [getValidationMethod](#getvalidationmethod-12)
    * [setValidationMethod](#setvalidationmethod-12)
    * [getErrorMessage](#geterrormessage-12)
    * [setErrorMessage](#seterrormessage-12)
    * [getName](#getname-32)
    * [render](#render-8)
    * [filter](#filter-1)
    * [countFissions](#countfissions-1)
    * [update](#update-1)
    * [clear](#clear-3)
    * [getPostTypes](#getposttypes-1)
    * [getContext](#getcontext-1)
    * [setContext](#setcontext-1)
    * [getPriority](#getpriority-1)
    * [setPriority](#setpriority-1)
* [MetaBoxModule](#metaboxmodule)
    * [apply_filters](#apply_filters)
    * [constructFilterHookName](#constructfilterhookname)
    * [add](#add-6)
    * [get](#get-5)
    * [findMetaKey](#findmetakey)
    * [getWPPostMeta](#getwppostmeta)
    * [getWPPostMetaByName](#getwppostmetabyname)
    * [remove](#remove-14)
    * [getInstance](#getinstance-9)
    * [getProxy](#getproxy-8)
* [MetaBoxModuleFacade](#metaboxmodulefacade)
    * [__construct](#__construct-38)
    * [prepModel](#prepmodel-1)
    * [prepController](#prepcontroller-2)
    * [registerModule](#registermodule-5)
    * [getInstance](#getinstance-10)
    * [render](#render-9)
    * [isViewComponent](#isviewcomponent-5)
    * [getViewComponentRealpath](#getviewcomponentrealpath-5)
    * [registerCommand](#registercommand-6)
    * [getCommand](#getcommand-6)
    * [removeCommand](#removecommand-6)
    * [hasCommand](#hascommand-6)
    * [registerProxy](#registerproxy-5)
    * [hasProxy](#hasproxy-5)
    * [getProxy](#getproxy-9)
    * [getKey](#getkey-5)
    * [setURL](#seturl-5)
    * [getURL](#geturl-5)
    * [setRoot](#setroot-5)
    * [getRoot](#getroot-5)
    * [onRegister](#onregister-24)
    * [getCacheDriver](#getcachedriver-6)
    * [setCacheDriver](#setcachedriver-5)
* [MetaBoxProxy](#metaboxproxy)
    * [__construct](#__construct-39)
    * [onRegister](#onregister-25)
    * [add](#add-7)
    * [delete](#delete-5)
    * [has](#has-4)
    * [count](#count-9)
    * [get](#get-6)
    * [getMap](#getmap-4)
    * [getName](#getname-33)
    * [initializeFacadeKey](#initializefacadekey-19)
    * [getFacade](#getfacade-21)
    * [getFacadeKey](#getfacadekey-20)
    * [getPostMetaByMetaKey](#getpostmetabymetakey)
    * [mapPostMeta](#mappostmeta)
    * [getPostMetaFromDB](#getpostmetafromdb)
    * [getPostMeta](#getpostmeta)
    * [getPostMetaByName](#getpostmetabyname)
* [Model](#model)
    * [__construct](#__construct-40)
    * [getInstance](#getinstance-11)
    * [registerProxy](#registerproxy-6)
    * [getProxy](#getproxy-10)
    * [hasProxy](#hasproxy-6)
* [NameObject](#nameobject)
    * [__construct](#__construct-41)
    * [getName](#getname-34)
    * [setName](#setname-29)
* [NetworkAdminMenuAction](#networkadminmenuaction)
    * [__construct](#__construct-42)
    * [register](#register-15)
    * [remove](#remove-15)
    * [execute](#execute-14)
    * [setName](#setname-30)
    * [getName](#getname-35)
    * [setExecutionLimit](#setexecutionlimit-14)
    * [getExecutionLimit](#getexecutionlimit-14)
    * [getExecutionCount](#getexecutioncount-14)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-14)
    * [onBeforeExecution](#onbeforeexecution-14)
    * [initializeFacadeKey](#initializefacadekey-20)
    * [getFacade](#getfacade-22)
    * [onRegister](#onregister-26)
    * [getFacadeKey](#getfacadekey-21)
* [NetworkAdminMenuPageProxy](#networkadminmenupageproxy)
    * [__construct](#__construct-43)
    * [onRegister](#onregister-27)
    * [add](#add-8)
    * [delete](#delete-6)
    * [has](#has-5)
    * [count](#count-10)
    * [get](#get-7)
    * [getMap](#getmap-5)
    * [getName](#getname-36)
    * [initializeFacadeKey](#initializefacadekey-21)
    * [getFacade](#getfacade-23)
    * [getFacadeKey](#getfacadekey-22)
* [Notification](#notification)
    * [__construct](#__construct-44)
    * [setValue](#setvalue-13)
    * [getValue](#getvalue-13)
    * [getName](#getname-37)
    * [setName](#setname-31)
* [NotificationModule](#notificationmodule)
    * [add](#add-9)
    * [getInstance](#getinstance-12)
    * [getProxy](#getproxy-11)
* [NotificationModuleFacade](#notificationmodulefacade)
    * [__construct](#__construct-45)
    * [registerModule](#registermodule-6)
    * [getInstance](#getinstance-13)
    * [render](#render-10)
    * [isViewComponent](#isviewcomponent-6)
    * [getViewComponentRealpath](#getviewcomponentrealpath-6)
    * [registerCommand](#registercommand-7)
    * [getCommand](#getcommand-7)
    * [removeCommand](#removecommand-7)
    * [hasCommand](#hascommand-7)
    * [registerProxy](#registerproxy-7)
    * [hasProxy](#hasproxy-7)
    * [getProxy](#getproxy-12)
    * [getKey](#getkey-6)
    * [setURL](#seturl-6)
    * [getURL](#geturl-6)
    * [setRoot](#setroot-6)
    * [getRoot](#getroot-6)
    * [onRegister](#onregister-28)
    * [getCacheDriver](#getcachedriver-7)
    * [setCacheDriver](#setcachedriver-6)
* [NotificationProxy](#notificationproxy)
    * [__construct](#__construct-46)
    * [onRegister](#onregister-29)
    * [add](#add-10)
    * [delete](#delete-7)
    * [has](#has-6)
    * [count](#count-11)
    * [get](#get-8)
    * [getMap](#getmap-6)
    * [getName](#getname-38)
    * [initializeFacadeKey](#initializefacadekey-22)
    * [getFacade](#getfacade-24)
    * [getFacadeKey](#getfacadekey-23)
    * [addAsSessionCookie](#addassessioncookie)
* [PageCacheAdminMenuPage](#pagecacheadminmenupage)
    * [__construct](#__construct-47)
    * [render](#render-11)
    * [isSubmenuPage](#issubmenupage-1)
    * [getPageTitle](#getpagetitle-1)
    * [setPageTitle](#setpagetitle-1)
    * [getMenuTitle](#getmenutitle-1)
    * [setMenuTitle](#setmenutitle-1)
    * [getCapability](#getcapability-1)
    * [setCapability](#setcapability-1)
    * [getMenuSlug](#getmenuslug-1)
    * [setMenuSlug](#setmenuslug-1)
    * [getIconURL](#geticonurl-1)
    * [setIconURL](#seticonurl-1)
    * [getPosition](#getposition-1)
    * [setPosition](#setposition-1)
    * [getParentSlug](#getparentslug-1)
    * [setParentSlug](#setparentslug-1)
* [PageCacheFacade](#pagecachefacade)
    * [__construct](#__construct-48)
    * [registerModule](#registermodule-7)
    * [getInstance](#getinstance-14)
    * [render](#render-12)
    * [isViewComponent](#isviewcomponent-7)
    * [getViewComponentRealpath](#getviewcomponentrealpath-7)
    * [registerCommand](#registercommand-8)
    * [getCommand](#getcommand-8)
    * [removeCommand](#removecommand-8)
    * [hasCommand](#hascommand-8)
    * [registerProxy](#registerproxy-8)
    * [hasProxy](#hasproxy-8)
    * [getProxy](#getproxy-13)
    * [getKey](#getkey-7)
    * [setURL](#seturl-7)
    * [getURL](#geturl-7)
    * [setRoot](#setroot-7)
    * [getRoot](#getroot-7)
    * [onRegister](#onregister-30)
    * [getCacheDriver](#getcachedriver-8)
    * [setCacheDriver](#setcachedriver-7)
    * [getPageCacheProxy](#getpagecacheproxy)
* [PageCacheModule](#pagecachemodule)
    * [activate](#activate-1)
    * [initialize](#initialize)
    * [hasLoggedInCookies](#hasloggedincookies)
    * [formatCachePagePathByURL](#formatcachepagepathbyurl)
    * [formatPageCacheRoot](#formatpagecacheroot)
    * [clearAll](#clearall-1)
    * [renderPageCache](#renderpagecache)
    * [minifyHTML](#minifyhtml)
    * [isGZIPAccepted](#isgzipaccepted)
    * [getModulesRoot](#getmodulesroot)
    * [hasExpired](#hasexpired)
    * [isWPCacheEnabled](#iswpcacheenabled)
    * [doesWPAdvancedCacheFileExists](#doeswpadvancedcachefileexists)
    * [getInstance](#getinstance-15)
    * [isIgnoreCacheMode](#isignorecachemode)
    * [getCurrentIndexHTML](#getcurrentindexhtml)
    * [getCurrentIndexHTMLGZ](#getcurrentindexhtmlgz)
    * [getCacheTemplatePath](#getcachetemplatepath)
    * [getOriginalTemplateInclude](#getoriginaltemplateinclude)
    * [setOriginalTemplateInclude](#setoriginaltemplateinclude)
    * [getPageCachePath](#getpagecachepath)
    * [getExpireTimeInSeconds](#getexpiretimeinseconds)
    * [clearByURI](#clearbyuri)
    * [getCurrentURL](#getcurrenturl)
* [PageCacheProxy](#pagecacheproxy)
    * [__construct](#__construct-49)
    * [onRegister](#onregister-31)
    * [add](#add-11)
    * [delete](#delete-8)
    * [has](#has-7)
    * [count](#count-12)
    * [get](#get-9)
    * [getMap](#getmap-7)
    * [getName](#getname-39)
    * [initializeFacadeKey](#initializefacadekey-23)
    * [getFacade](#getfacade-25)
    * [getFacadeKey](#getfacadekey-24)
    * [listIndexes](#listindexes)
    * [clearByURI](#clearbyuri-1)
    * [clearAll](#clearall-2)
* [PostType](#posttype)
    * [__construct](#__construct-50)
    * [getName](#getname-40)
    * [setName](#setname-32)
    * [getPublicSlug](#getpublicslug)
    * [addColumn](#addcolumn-1)
    * [setArg](#setarg-1)
    * [getArg](#getarg-1)
    * [setArgs](#setargs-1)
    * [getArgs](#getargs-1)
    * [getMessages](#getmessages)
    * [setMessages](#setmessages)
    * [filter_insert_post_data](#filter_insert_post_data)
    * [filter_default_title](#filter_default_title)
    * [filter_messages](#filter_messages)
    * [action_insert](#action_insert)
    * [action_load_admin_page](#action_load_admin_page)
    * [action_save](#action_save)
    * [action_updated](#action_updated)
    * [action_pre_update](#action_pre_update)
    * [filter_manage_columns](#filter_manage_columns)
    * [filter_manage_sortable_columns](#filter_manage_sortable_columns)
    * [action_custom_column](#action_custom_column)
* [PostTypeModule](#posttypemodule)
    * [add](#add-12)
    * [getInstance](#getinstance-16)
    * [getProxy](#getproxy-14)
* [PostTypeModuleFacade](#posttypemodulefacade)
    * [__construct](#__construct-51)
    * [registerModule](#registermodule-8)
    * [getInstance](#getinstance-17)
    * [render](#render-13)
    * [isViewComponent](#isviewcomponent-8)
    * [getViewComponentRealpath](#getviewcomponentrealpath-8)
    * [registerCommand](#registercommand-9)
    * [getCommand](#getcommand-9)
    * [removeCommand](#removecommand-9)
    * [hasCommand](#hascommand-9)
    * [registerProxy](#registerproxy-9)
    * [hasProxy](#hasproxy-9)
    * [getProxy](#getproxy-15)
    * [getKey](#getkey-8)
    * [setURL](#seturl-8)
    * [getURL](#geturl-8)
    * [setRoot](#setroot-8)
    * [getRoot](#getroot-8)
    * [onRegister](#onregister-32)
    * [getCacheDriver](#getcachedriver-9)
    * [setCacheDriver](#setcachedriver-8)
* [PostTypeProxy](#posttypeproxy)
    * [__construct](#__construct-52)
    * [onRegister](#onregister-33)
    * [add](#add-13)
    * [delete](#delete-9)
    * [has](#has-8)
    * [count](#count-13)
    * [get](#get-10)
    * [getMap](#getmap-8)
    * [getName](#getname-41)
    * [initializeFacadeKey](#initializefacadekey-24)
    * [getFacade](#getfacade-26)
    * [getFacadeKey](#getfacadekey-25)
    * [init](#init)
    * [admin_init](#admin_init)
    * [current_screen](#current_screen)
    * [post_updated](#post_updated)
    * [pre_post_update](#pre_post_update)
    * [wp_insert_post](#wp_insert_post)
    * [default_title](#default_title)
    * [wp_insert_post_data](#wp_insert_post_data)
    * [post_updated_messages](#post_updated_messages)
* [Proxy](#proxy)
    * [initializeFacadeKey](#initializefacadekey-25)
    * [getFacade](#getfacade-27)
    * [onRegister](#onregister-34)
    * [getFacadeKey](#getfacadekey-26)
    * [__construct](#__construct-53)
    * [add](#add-14)
    * [delete](#delete-10)
    * [has](#has-9)
    * [count](#count-14)
    * [get](#get-11)
    * [getMap](#getmap-9)
    * [getName](#getname-42)
* [SavePostAction](#savepostaction)
    * [__construct](#__construct-54)
    * [register](#register-16)
    * [remove](#remove-16)
    * [execute](#execute-15)
    * [setName](#setname-33)
    * [getName](#getname-43)
    * [setExecutionLimit](#setexecutionlimit-15)
    * [getExecutionLimit](#getexecutionlimit-15)
    * [getExecutionCount](#getexecutioncount-15)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-15)
    * [onBeforeExecution](#onbeforeexecution-15)
    * [initializeFacadeKey](#initializefacadekey-26)
    * [getFacade](#getfacade-28)
    * [onRegister](#onregister-35)
    * [getFacadeKey](#getfacadekey-27)
* [Select2FormInput](#select2forminput)
    * [__construct](#__construct-55)
    * [addOption](#addoption)
    * [removeOption](#removeoption)
    * [removeOptions](#removeoptions)
    * [getOptions](#getoptions)
    * [formatFormElementOutput](#formatformelementoutput-13)
    * [setDefaultValue](#setdefaultvalue-13)
    * [setValue](#setvalue-14)
    * [getValue](#getvalue-14)
    * [isValueSet](#isvalueset)
    * [formatOutput](#formatoutput-13)
    * [getElementName](#getelementname-13)
    * [getFormElementAttributes](#getformelementattributes-13)
    * [formatHeaderOutput](#formatheaderoutput-13)
    * [formatFooterOutput](#formatfooteroutput-13)
    * [getType](#gettype-2)
    * [setType](#settype-2)
    * [isReadOnly](#isreadonly-2)
    * [setReadOnly](#setreadonly-2)
    * [getPlaceholder](#getplaceholder-2)
    * [setPlaceholder](#setplaceholder-2)
    * [getAccept](#getaccept-2)
    * [setAccept](#setaccept-2)
    * [isAutocomplete](#isautocomplete-2)
    * [setAutocomplete](#setautocomplete-2)
    * [getSubmittedFile](#getsubmittedfile-2)
    * [isAutofocus](#isautofocus-2)
    * [setAutofocus](#setautofocus-2)
    * [getMin](#getmin-2)
    * [setMin](#setmin-2)
    * [getMax](#getmax-2)
    * [setMax](#setmax-2)
    * [getMaxlength](#getmaxlength-2)
    * [setMaxlength](#setmaxlength-2)
    * [isMultiple](#ismultiple-2)
    * [setMultiple](#setmultiple-2)
    * [getPattern](#getpattern-2)
    * [setPattern](#setpattern-2)
    * [isRequired](#isrequired-2)
    * [setRequired](#setrequired-2)
    * [getAlt](#getalt-2)
    * [setAlt](#setalt-2)
    * [isChecked](#ischecked-2)
    * [isDisabled](#isdisabled-2)
    * [setDisabled](#setdisabled-2)
    * [getSize](#getsize-2)
    * [setSize](#setsize-2)
    * [getSrc](#getsrc-2)
    * [setSrc](#setsrc-2)
    * [getStep](#getstep-2)
    * [setStep](#setstep-2)
    * [getWidth](#getwidth-3)
    * [setWidth](#setwidth-3)
    * [getHeight](#getheight-3)
    * [setHeight](#setheight-3)
    * [sanitizeID](#sanitizeid-13)
    * [sanitizeName](#sanitizename-13)
    * [matchElementName](#matchelementname-13)
    * [extractNames](#extractnames-13)
    * [extractAncestorName](#extractancestorname-13)
    * [extractAncestorIndex](#extractancestorindex-13)
    * [extractGroupNames](#extractgroupnames-13)
    * [parse](#parse-13)
    * [reset](#reset-13)
    * [clearError](#clearerror-13)
    * [validate](#validate-13)
    * [setLabel](#setlabel-13)
    * [getLabel](#getlabel-13)
    * [setDescription](#setdescription-13)
    * [getDescription](#getdescription-13)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-13)
    * [output](#output-13)
    * [formatErrorMessageOutput](#formaterrormessageoutput-13)
    * [isSingle](#issingle-13)
    * [setSingle](#setsingle-13)
    * [getIndex](#getindex-13)
    * [setIndex](#setindex-13)
    * [setName](#setname-34)
    * [getID](#getid-13)
    * [getDefaultValue](#getdefaultvalue-13)
    * [hasParent](#hasparent-13)
    * [setParentName](#setparentname-13)
    * [getParentName](#getparentname-13)
    * [getValidationMethod](#getvalidationmethod-13)
    * [setValidationMethod](#setvalidationmethod-13)
    * [getErrorMessage](#geterrormessage-13)
    * [hasError](#haserror-13)
    * [setErrorMessage](#seterrormessage-13)
    * [getName](#getname-44)
    * [getSelect2Options](#getselect2options)
    * [setSelect2Options](#setselect2options)
* [SelectFormInput](#selectforminput)
    * [__construct](#__construct-56)
    * [formatOutput](#formatoutput-14)
    * [getElementName](#getelementname-14)
    * [formatFormElementOutput](#formatformelementoutput-14)
    * [getFormElementAttributes](#getformelementattributes-14)
    * [formatHeaderOutput](#formatheaderoutput-14)
    * [formatFooterOutput](#formatfooteroutput-14)
    * [setValue](#setvalue-15)
    * [getType](#gettype-3)
    * [setType](#settype-3)
    * [isReadOnly](#isreadonly-3)
    * [setReadOnly](#setreadonly-3)
    * [getPlaceholder](#getplaceholder-3)
    * [setPlaceholder](#setplaceholder-3)
    * [getAccept](#getaccept-3)
    * [setAccept](#setaccept-3)
    * [isAutocomplete](#isautocomplete-3)
    * [setAutocomplete](#setautocomplete-3)
    * [getSubmittedFile](#getsubmittedfile-3)
    * [isAutofocus](#isautofocus-3)
    * [setAutofocus](#setautofocus-3)
    * [getMin](#getmin-3)
    * [setMin](#setmin-3)
    * [getMax](#getmax-3)
    * [setMax](#setmax-3)
    * [getMaxlength](#getmaxlength-3)
    * [setMaxlength](#setmaxlength-3)
    * [isMultiple](#ismultiple-3)
    * [setMultiple](#setmultiple-3)
    * [getPattern](#getpattern-3)
    * [setPattern](#setpattern-3)
    * [isRequired](#isrequired-3)
    * [setRequired](#setrequired-3)
    * [getAlt](#getalt-3)
    * [setAlt](#setalt-3)
    * [isChecked](#ischecked-3)
    * [isDisabled](#isdisabled-3)
    * [setDisabled](#setdisabled-3)
    * [getSize](#getsize-3)
    * [setSize](#setsize-3)
    * [getSrc](#getsrc-3)
    * [setSrc](#setsrc-3)
    * [getStep](#getstep-3)
    * [setStep](#setstep-3)
    * [getWidth](#getwidth-4)
    * [setWidth](#setwidth-4)
    * [getHeight](#getheight-4)
    * [setHeight](#setheight-4)
    * [sanitizeID](#sanitizeid-14)
    * [sanitizeName](#sanitizename-14)
    * [matchElementName](#matchelementname-14)
    * [extractNames](#extractnames-14)
    * [extractAncestorName](#extractancestorname-14)
    * [extractAncestorIndex](#extractancestorindex-14)
    * [extractGroupNames](#extractgroupnames-14)
    * [parse](#parse-14)
    * [reset](#reset-14)
    * [clearError](#clearerror-14)
    * [validate](#validate-14)
    * [setLabel](#setlabel-14)
    * [getLabel](#getlabel-14)
    * [setDescription](#setdescription-14)
    * [getDescription](#getdescription-14)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-14)
    * [output](#output-14)
    * [formatErrorMessageOutput](#formaterrormessageoutput-14)
    * [isSingle](#issingle-14)
    * [setSingle](#setsingle-14)
    * [getIndex](#getindex-14)
    * [setIndex](#setindex-14)
    * [setName](#setname-35)
    * [getID](#getid-14)
    * [getValue](#getvalue-15)
    * [getDefaultValue](#getdefaultvalue-14)
    * [setDefaultValue](#setdefaultvalue-14)
    * [hasParent](#hasparent-14)
    * [setParentName](#setparentname-14)
    * [getParentName](#getparentname-14)
    * [getValidationMethod](#getvalidationmethod-14)
    * [setValidationMethod](#setvalidationmethod-14)
    * [getErrorMessage](#geterrormessage-14)
    * [hasError](#haserror-14)
    * [setErrorMessage](#seterrormessage-14)
    * [getName](#getname-45)
    * [addOption](#addoption-1)
    * [removeOption](#removeoption-1)
    * [removeOptions](#removeoptions-1)
    * [getOptions](#getoptions-1)
    * [isValueSet](#isvalueset-1)
* [SelectPickerFormInput](#selectpickerforminput)
    * [__construct](#__construct-57)
    * [addOption](#addoption-2)
    * [removeOption](#removeoption-2)
    * [removeOptions](#removeoptions-2)
    * [getOptions](#getoptions-2)
    * [formatFormElementOutput](#formatformelementoutput-15)
    * [setDefaultValue](#setdefaultvalue-15)
    * [setValue](#setvalue-16)
    * [getValue](#getvalue-16)
    * [isValueSet](#isvalueset-2)
    * [formatOutput](#formatoutput-15)
    * [getElementName](#getelementname-15)
    * [getFormElementAttributes](#getformelementattributes-15)
    * [formatHeaderOutput](#formatheaderoutput-15)
    * [formatFooterOutput](#formatfooteroutput-15)
    * [getType](#gettype-4)
    * [setType](#settype-4)
    * [isReadOnly](#isreadonly-4)
    * [setReadOnly](#setreadonly-4)
    * [getPlaceholder](#getplaceholder-4)
    * [setPlaceholder](#setplaceholder-4)
    * [getAccept](#getaccept-4)
    * [setAccept](#setaccept-4)
    * [isAutocomplete](#isautocomplete-4)
    * [setAutocomplete](#setautocomplete-4)
    * [getSubmittedFile](#getsubmittedfile-4)
    * [isAutofocus](#isautofocus-4)
    * [setAutofocus](#setautofocus-4)
    * [getMin](#getmin-4)
    * [setMin](#setmin-4)
    * [getMax](#getmax-4)
    * [setMax](#setmax-4)
    * [getMaxlength](#getmaxlength-4)
    * [setMaxlength](#setmaxlength-4)
    * [isMultiple](#ismultiple-4)
    * [setMultiple](#setmultiple-4)
    * [getPattern](#getpattern-4)
    * [setPattern](#setpattern-4)
    * [isRequired](#isrequired-4)
    * [setRequired](#setrequired-4)
    * [getAlt](#getalt-4)
    * [setAlt](#setalt-4)
    * [isChecked](#ischecked-4)
    * [isDisabled](#isdisabled-4)
    * [setDisabled](#setdisabled-4)
    * [getSize](#getsize-4)
    * [setSize](#setsize-4)
    * [getSrc](#getsrc-4)
    * [setSrc](#setsrc-4)
    * [getStep](#getstep-4)
    * [setStep](#setstep-4)
    * [getWidth](#getwidth-5)
    * [setWidth](#setwidth-5)
    * [getHeight](#getheight-5)
    * [setHeight](#setheight-5)
    * [sanitizeID](#sanitizeid-15)
    * [sanitizeName](#sanitizename-15)
    * [matchElementName](#matchelementname-15)
    * [extractNames](#extractnames-15)
    * [extractAncestorName](#extractancestorname-15)
    * [extractAncestorIndex](#extractancestorindex-15)
    * [extractGroupNames](#extractgroupnames-15)
    * [parse](#parse-15)
    * [reset](#reset-15)
    * [clearError](#clearerror-15)
    * [validate](#validate-15)
    * [setLabel](#setlabel-15)
    * [getLabel](#getlabel-15)
    * [setDescription](#setdescription-15)
    * [getDescription](#getdescription-15)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-15)
    * [output](#output-15)
    * [formatErrorMessageOutput](#formaterrormessageoutput-15)
    * [isSingle](#issingle-15)
    * [setSingle](#setsingle-15)
    * [getIndex](#getindex-15)
    * [setIndex](#setindex-15)
    * [setName](#setname-36)
    * [getID](#getid-15)
    * [getDefaultValue](#getdefaultvalue-15)
    * [hasParent](#hasparent-15)
    * [setParentName](#setparentname-15)
    * [getParentName](#getparentname-15)
    * [getValidationMethod](#getvalidationmethod-15)
    * [setValidationMethod](#setvalidationmethod-15)
    * [getErrorMessage](#geterrormessage-15)
    * [hasError](#haserror-15)
    * [setErrorMessage](#seterrormessage-15)
    * [getName](#getname-46)
    * [setOptionSubtext](#setoptionsubtext)
    * [setOptionContent](#setoptioncontent)
    * [isLiveSearchEnabled](#islivesearchenabled)
    * [setLiveSearchEnabled](#setlivesearchenabled)
    * [isShowSubtext](#isshowsubtext)
    * [setShowSubtext](#setshowsubtext)
* [Settings](#settings)
    * [__construct](#__construct-58)
    * [parse](#parse-16)
    * [resetFissions](#resetfissions-5)
    * [count](#count-15)
    * [findFormElementByElementName](#findformelementbyelementname-9)
    * [getValueMapByElementName](#getvaluemapbyelementname-9)
    * [switchToFission](#switchtofission-5)
    * [formatOutput](#formatoutput-16)
    * [formatHeaderOutput](#formatheaderoutput-16)
    * [formatFooterOutput](#formatfooteroutput-16)
    * [getFormElementByElementName](#getformelementbyelementname-9)
    * [hasReachedMax](#hasreachedmax-5)
    * [setSingle](#setsingle-16)
    * [getMaximumFissions](#getmaximumfissions-5)
    * [setMaximumFissions](#setmaximumfissions-5)
    * [getMinimumFissions](#getminimumfissions-5)
    * [setMinimumFissions](#setminimumfissions-5)
    * [setCurrentValueToFission](#setcurrentvaluetofission-5)
    * [setValueByFission](#setvaluebyfission-5)
    * [setFissionsValue](#setfissionsvalue-5)
    * [getFissionsValue](#getfissionsvalue-5)
    * [getValueMapAt](#getvaluemapat-9)
    * [getFissionsValueFlatten](#getfissionsvalueflatten-5)
    * [getFissionValueAt](#getfissionvalueat-5)
    * [getErrors](#geterrors-9)
    * [addFormElement](#addformelement-9)
    * [removeFormElement](#removeformelement-9)
    * [findFormElementByName](#findformelementbyname-9)
    * [formatRootElementName](#formatrootelementname-9)
    * [formatFormElementOutput](#formatformelementoutput-16)
    * [validate](#validate-16)
    * [reset](#reset-16)
    * [clearErrors](#clearerrors-9)
    * [getFlatErrors](#getflaterrors-9)
    * [getFormElements](#getformelements-9)
    * [setFormElements](#setformelements-9)
    * [getFormElementByName](#getformelementbyname-9)
    * [getFormElementByElementID](#getformelementbyelementid-9)
    * [setValue](#setvalue-17)
    * [getValue](#getvalue-17)
    * [getFlatValue](#getflatvalue-9)
    * [getNameAsParent](#getnameasparent-9)
    * [setParentName](#setparentname-16)
    * [setIndex](#setindex-16)
    * [hasError](#haserror-16)
    * [sanitizeID](#sanitizeid-16)
    * [sanitizeName](#sanitizename-16)
    * [matchElementName](#matchelementname-16)
    * [extractNames](#extractnames-16)
    * [extractAncestorName](#extractancestorname-16)
    * [extractAncestorIndex](#extractancestorindex-16)
    * [extractGroupNames](#extractgroupnames-16)
    * [clearError](#clearerror-16)
    * [setLabel](#setlabel-16)
    * [getLabel](#getlabel-16)
    * [setDescription](#setdescription-16)
    * [getDescription](#getdescription-16)
    * [getFormElementAttributes](#getformelementattributes-16)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-16)
    * [output](#output-16)
    * [formatErrorMessageOutput](#formaterrormessageoutput-16)
    * [isSingle](#issingle-16)
    * [getIndex](#getindex-16)
    * [setName](#setname-37)
    * [getID](#getid-16)
    * [getDefaultValue](#getdefaultvalue-16)
    * [setDefaultValue](#setdefaultvalue-16)
    * [hasParent](#hasparent-16)
    * [getParentName](#getparentname-16)
    * [getElementName](#getelementname-16)
    * [getValidationMethod](#getvalidationmethod-16)
    * [setValidationMethod](#setvalidationmethod-16)
    * [getErrorMessage](#geterrormessage-16)
    * [setErrorMessage](#seterrormessage-16)
    * [getName](#getname-47)
    * [register](#register-17)
    * [sanitize](#sanitize-1)
    * [render](#render-14)
    * [renderField](#renderfield-1)
    * [getPageName](#getpagename-1)
    * [setPageName](#setpagename-1)
    * [isAutoload](#isautoload-1)
    * [setAutoload](#setautoload-1)
    * [getSectionName](#getsectionname-1)
    * [getGroupName](#getgroupname-1)
* [SettingsModule](#settingsmodule)
    * [add](#add-15)
    * [get](#get-12)
    * [getInstance](#getinstance-18)
    * [getProxy](#getproxy-16)
* [SettingsModuleFacade](#settingsmodulefacade)
    * [__construct](#__construct-59)
    * [registerModule](#registermodule-9)
    * [getInstance](#getinstance-19)
    * [render](#render-15)
    * [isViewComponent](#isviewcomponent-9)
    * [getViewComponentRealpath](#getviewcomponentrealpath-9)
    * [registerCommand](#registercommand-10)
    * [getCommand](#getcommand-10)
    * [removeCommand](#removecommand-10)
    * [hasCommand](#hascommand-10)
    * [registerProxy](#registerproxy-10)
    * [hasProxy](#hasproxy-10)
    * [getProxy](#getproxy-17)
    * [getKey](#getkey-9)
    * [setURL](#seturl-9)
    * [getURL](#geturl-9)
    * [setRoot](#setroot-9)
    * [getRoot](#getroot-9)
    * [onRegister](#onregister-36)
    * [getCacheDriver](#getcachedriver-10)
    * [setCacheDriver](#setcachedriver-9)
* [SettingsProxy](#settingsproxy)
    * [__construct](#__construct-60)
    * [onRegister](#onregister-37)
    * [add](#add-16)
    * [delete](#delete-11)
    * [has](#has-10)
    * [count](#count-16)
    * [get](#get-13)
    * [getMap](#getmap-10)
    * [getName](#getname-48)
    * [initializeFacadeKey](#initializefacadekey-27)
    * [getFacade](#getfacade-29)
    * [getFacadeKey](#getfacadekey-28)
    * [registerAll](#registerall)
* [SetupAdvancedCacheAction](#setupadvancedcacheaction)
    * [__construct](#__construct-61)
    * [register](#register-18)
    * [remove](#remove-17)
    * [execute](#execute-16)
    * [setName](#setname-38)
    * [getName](#getname-49)
    * [setExecutionLimit](#setexecutionlimit-16)
    * [getExecutionLimit](#getexecutionlimit-16)
    * [getExecutionCount](#getexecutioncount-16)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-16)
    * [onBeforeExecution](#onbeforeexecution-16)
    * [initializeFacadeKey](#initializefacadekey-28)
    * [getFacade](#getfacade-30)
    * [onRegister](#onregister-38)
    * [getFacadeKey](#getfacadekey-29)
* [ShortcodeCommand](#shortcodecommand)
    * [register](#register-19)
    * [execute](#execute-17)
    * [remove](#remove-18)
    * [setName](#setname-39)
    * [getName](#getname-50)
    * [setExecutionLimit](#setexecutionlimit-17)
    * [getExecutionLimit](#getexecutionlimit-17)
    * [getExecutionCount](#getexecutioncount-17)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-17)
    * [onBeforeExecution](#onbeforeexecution-17)
    * [initializeFacadeKey](#initializefacadekey-29)
    * [getFacade](#getfacade-31)
    * [onRegister](#onregister-39)
    * [getFacadeKey](#getfacadekey-30)
* [SystemApp](#systemapp)
    * [getInstance](#getinstance-20)
* [SystemAppFacade](#systemappfacade)
    * [__construct](#__construct-62)
    * [registerModule](#registermodule-10)
    * [getInstance](#getinstance-21)
    * [render](#render-16)
    * [isViewComponent](#isviewcomponent-10)
    * [getViewComponentRealpath](#getviewcomponentrealpath-10)
    * [registerCommand](#registercommand-11)
    * [getCommand](#getcommand-11)
    * [removeCommand](#removecommand-11)
    * [hasCommand](#hascommand-11)
    * [registerProxy](#registerproxy-11)
    * [hasProxy](#hasproxy-11)
    * [getProxy](#getproxy-18)
    * [getKey](#getkey-10)
    * [setURL](#seturl-10)
    * [getURL](#geturl-10)
    * [setRoot](#setroot-10)
    * [getRoot](#getroot-10)
    * [onRegister](#onregister-40)
    * [getCacheDriver](#getcachedriver-11)
    * [setCacheDriver](#setcachedriver-10)
* [Taxonomy](#taxonomy)
    * [__construct](#__construct-63)
    * [getName](#getname-51)
    * [setName](#setname-40)
    * [wp_register](#wp_register-1)
    * [wp_render](#wp_render-1)
    * [wp_filter_manage_columns](#wp_filter_manage_columns-1)
    * [wp_action_manage_custom_column](#wp_action_manage_custom_column-1)
    * [addColumn](#addcolumn-2)
    * [getColumn](#getcolumn-1)
    * [getObjectTypes](#getobjecttypes-1)
    * [setObjectTypes](#setobjecttypes-1)
    * [getArgs](#getargs-2)
    * [setArgs](#setargs-2)
    * [setArg](#setarg-2)
    * [getArg](#getarg-2)
* [TaxonomyModule](#taxonomymodule)
    * [add](#add-17)
    * [getInstance](#getinstance-22)
    * [getProxy](#getproxy-19)
* [TaxonomyModuleFacade](#taxonomymodulefacade)
    * [__construct](#__construct-64)
    * [prepModel](#prepmodel-2)
    * [registerModule](#registermodule-11)
    * [getInstance](#getinstance-23)
    * [render](#render-17)
    * [isViewComponent](#isviewcomponent-11)
    * [getViewComponentRealpath](#getviewcomponentrealpath-11)
    * [registerCommand](#registercommand-12)
    * [getCommand](#getcommand-12)
    * [removeCommand](#removecommand-12)
    * [hasCommand](#hascommand-12)
    * [registerProxy](#registerproxy-12)
    * [hasProxy](#hasproxy-12)
    * [getProxy](#getproxy-20)
    * [getKey](#getkey-11)
    * [setURL](#seturl-11)
    * [getURL](#geturl-11)
    * [setRoot](#setroot-11)
    * [getRoot](#getroot-11)
    * [onRegister](#onregister-41)
    * [getCacheDriver](#getcachedriver-12)
    * [setCacheDriver](#setcachedriver-11)
* [TaxonomyProxy](#taxonomyproxy)
    * [__construct](#__construct-65)
    * [onRegister](#onregister-42)
    * [add](#add-18)
    * [delete](#delete-12)
    * [has](#has-11)
    * [count](#count-17)
    * [get](#get-14)
    * [getMap](#getmap-11)
    * [getName](#getname-52)
    * [initializeFacadeKey](#initializefacadekey-30)
    * [getFacade](#getfacade-32)
    * [getFacadeKey](#getfacadekey-31)
    * [init](#init-1)
* [TemplateIncludeFilter](#templateincludefilter)
    * [register](#register-20)
    * [remove](#remove-19)
    * [__construct](#__construct-66)
    * [execute](#execute-18)
    * [setName](#setname-41)
    * [getName](#getname-53)
    * [setExecutionLimit](#setexecutionlimit-18)
    * [getExecutionLimit](#getexecutionlimit-18)
    * [getExecutionCount](#getexecutioncount-18)
    * [hasReachedExecutionLimit](#hasreachedexecutionlimit-18)
    * [onBeforeExecution](#onbeforeexecution-18)
    * [initializeFacadeKey](#initializefacadekey-31)
    * [getFacade](#getfacade-33)
    * [onRegister](#onregister-43)
    * [getFacadeKey](#getfacadekey-32)
* [TextAreaFormInput](#textareaforminput)
    * [__construct](#__construct-67)
    * [formatOutput](#formatoutput-17)
    * [getElementName](#getelementname-17)
    * [formatFormElementOutput](#formatformelementoutput-17)
    * [getFormElementAttributes](#getformelementattributes-17)
    * [formatHeaderOutput](#formatheaderoutput-17)
    * [formatFooterOutput](#formatfooteroutput-17)
    * [setValue](#setvalue-18)
    * [getType](#gettype-5)
    * [setType](#settype-5)
    * [isReadOnly](#isreadonly-5)
    * [setReadOnly](#setreadonly-5)
    * [getPlaceholder](#getplaceholder-5)
    * [setPlaceholder](#setplaceholder-5)
    * [getAccept](#getaccept-5)
    * [setAccept](#setaccept-5)
    * [isAutocomplete](#isautocomplete-5)
    * [setAutocomplete](#setautocomplete-5)
    * [getSubmittedFile](#getsubmittedfile-5)
    * [isAutofocus](#isautofocus-5)
    * [setAutofocus](#setautofocus-5)
    * [getMin](#getmin-5)
    * [setMin](#setmin-5)
    * [getMax](#getmax-5)
    * [setMax](#setmax-5)
    * [getMaxlength](#getmaxlength-5)
    * [setMaxlength](#setmaxlength-5)
    * [isMultiple](#ismultiple-5)
    * [setMultiple](#setmultiple-5)
    * [getPattern](#getpattern-5)
    * [setPattern](#setpattern-5)
    * [isRequired](#isrequired-5)
    * [setRequired](#setrequired-5)
    * [getAlt](#getalt-5)
    * [setAlt](#setalt-5)
    * [isChecked](#ischecked-5)
    * [isDisabled](#isdisabled-5)
    * [setDisabled](#setdisabled-5)
    * [getSize](#getsize-5)
    * [setSize](#setsize-5)
    * [getSrc](#getsrc-5)
    * [setSrc](#setsrc-5)
    * [getStep](#getstep-5)
    * [setStep](#setstep-5)
    * [getWidth](#getwidth-6)
    * [setWidth](#setwidth-6)
    * [getHeight](#getheight-6)
    * [setHeight](#setheight-6)
    * [sanitizeID](#sanitizeid-17)
    * [sanitizeName](#sanitizename-17)
    * [matchElementName](#matchelementname-17)
    * [extractNames](#extractnames-17)
    * [extractAncestorName](#extractancestorname-17)
    * [extractAncestorIndex](#extractancestorindex-17)
    * [extractGroupNames](#extractgroupnames-17)
    * [parse](#parse-17)
    * [reset](#reset-17)
    * [clearError](#clearerror-17)
    * [validate](#validate-17)
    * [setLabel](#setlabel-17)
    * [getLabel](#getlabel-17)
    * [setDescription](#setdescription-17)
    * [getDescription](#getdescription-17)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-17)
    * [output](#output-17)
    * [formatErrorMessageOutput](#formaterrormessageoutput-17)
    * [isSingle](#issingle-17)
    * [setSingle](#setsingle-17)
    * [getIndex](#getindex-17)
    * [setIndex](#setindex-17)
    * [setName](#setname-42)
    * [getID](#getid-17)
    * [getValue](#getvalue-18)
    * [getDefaultValue](#getdefaultvalue-17)
    * [setDefaultValue](#setdefaultvalue-17)
    * [hasParent](#hasparent-17)
    * [setParentName](#setparentname-17)
    * [getParentName](#getparentname-17)
    * [getValidationMethod](#getvalidationmethod-17)
    * [setValidationMethod](#setvalidationmethod-17)
    * [getErrorMessage](#geterrormessage-17)
    * [hasError](#haserror-17)
    * [setErrorMessage](#seterrormessage-17)
    * [getName](#getname-54)
    * [getRows](#getrows)
    * [setRows](#setrows)
* [TutoMVC](#tutomvc)
    * [initialize](#initialize-1)
    * [startup](#startup)
    * [getRoot](#getroot-12)
    * [getDocumentRoot](#getdocumentroot)
    * [getWPRelativeRoot](#getwprelativeroot)
    * [getURL](#geturl-12)
    * [getVersion](#getversion)
    * [getPackageAsJSON](#getpackageasjson)
* [URLUtil](#urlutil)
    * [formatCurrentURL](#formatcurrenturl)
* [ValueObject](#valueobject)
    * [__construct](#__construct-68)
    * [getName](#getname-55)
    * [setName](#setname-43)
    * [setValue](#setvalue-19)
    * [getValue](#getvalue-19)
* [View](#view)
    * [__construct](#__construct-69)
    * [getInstance](#getinstance-24)
    * [render](#render-18)
    * [getViewComponentRealpath](#getviewcomponentrealpath-12)
* [ViewCacheFacade](#viewcachefacade)
    * [__construct](#__construct-70)
    * [registerModule](#registermodule-12)
    * [getInstance](#getinstance-25)
    * [render](#render-19)
    * [isViewComponent](#isviewcomponent-12)
    * [getViewComponentRealpath](#getviewcomponentrealpath-13)
    * [registerCommand](#registercommand-13)
    * [getCommand](#getcommand-13)
    * [removeCommand](#removecommand-13)
    * [hasCommand](#hascommand-13)
    * [registerProxy](#registerproxy-13)
    * [hasProxy](#hasproxy-13)
    * [getProxy](#getproxy-21)
    * [getKey](#getkey-12)
    * [setURL](#seturl-12)
    * [getURL](#geturl-13)
    * [setRoot](#setroot-12)
    * [getRoot](#getroot-13)
    * [onRegister](#onregister-44)
    * [getCacheDriver](#getcachedriver-13)
    * [setCacheDriver](#setcachedriver-12)
    * [getViewCacheProxy](#getviewcacheproxy)
* [ViewCacheModule](#viewcachemodule)
    * [render](#render-20)
    * [clearAll](#clearall-3)
    * [getInstance](#getinstance-26)
* [ViewCacheProxy](#viewcacheproxy)
    * [__construct](#__construct-71)
    * [clear](#clear-4)
    * [clearAll](#clearall-4)
    * [add](#add-19)
    * [get](#get-15)
    * [delete](#delete-13)
    * [has](#has-12)
    * [setCacheExpirationTimeInSeconds](#setcacheexpirationtimeinseconds-1)
    * [getCacheExpirationTimeInSeconds](#getcacheexpirationtimeinseconds-1)
    * [getCacheGroupName](#getcachegroupname-1)
    * [getCacheDriver](#getcachedriver-14)
    * [onRegister](#onregister-45)
    * [count](#count-18)
    * [getMap](#getmap-12)
    * [getName](#getname-56)
    * [initializeFacadeKey](#initializefacadekey-32)
    * [getFacade](#getfacade-34)
    * [getFacadeKey](#getfacadekey-33)
    * [formatKey](#formatkey)
* [WPAdminColumn](#wpadmincolumn)
    * [__construct](#__construct-72)
    * [getName](#getname-57)
    * [setName](#setname-44)
    * [render](#render-21)
    * [getTitle](#gettitle-1)
    * [setTitle](#settitle-1)
    * [isSortable](#issortable)
    * [setIsSortable](#setissortable)
* [WPAdminTaxonomyColumn](#wpadmintaxonomycolumn)
    * [__construct](#__construct-73)
    * [getName](#getname-58)
    * [setName](#setname-45)
    * [render](#render-22)
    * [getTitle](#gettitle-2)
    * [setTitle](#settitle-2)
* [WPAttachmentFormInput](#wpattachmentforminput)
    * [__construct](#__construct-74)
    * [addOption](#addoption-3)
    * [removeOption](#removeoption-3)
    * [removeOptions](#removeoptions-3)
    * [getOptions](#getoptions-3)
    * [formatFormElementOutput](#formatformelementoutput-18)
    * [setDefaultValue](#setdefaultvalue-18)
    * [setValue](#setvalue-20)
    * [getValue](#getvalue-20)
    * [isValueSet](#isvalueset-3)
    * [formatOutput](#formatoutput-18)
    * [getElementName](#getelementname-18)
    * [getFormElementAttributes](#getformelementattributes-18)
    * [formatHeaderOutput](#formatheaderoutput-18)
    * [formatFooterOutput](#formatfooteroutput-18)
    * [getType](#gettype-6)
    * [setType](#settype-6)
    * [isReadOnly](#isreadonly-6)
    * [setReadOnly](#setreadonly-6)
    * [getPlaceholder](#getplaceholder-6)
    * [setPlaceholder](#setplaceholder-6)
    * [getAccept](#getaccept-6)
    * [setAccept](#setaccept-6)
    * [isAutocomplete](#isautocomplete-6)
    * [setAutocomplete](#setautocomplete-6)
    * [getSubmittedFile](#getsubmittedfile-6)
    * [isAutofocus](#isautofocus-6)
    * [setAutofocus](#setautofocus-6)
    * [getMin](#getmin-6)
    * [setMin](#setmin-6)
    * [getMax](#getmax-6)
    * [setMax](#setmax-6)
    * [getMaxlength](#getmaxlength-6)
    * [setMaxlength](#setmaxlength-6)
    * [isMultiple](#ismultiple-6)
    * [setMultiple](#setmultiple-6)
    * [getPattern](#getpattern-6)
    * [setPattern](#setpattern-6)
    * [isRequired](#isrequired-6)
    * [setRequired](#setrequired-6)
    * [getAlt](#getalt-6)
    * [setAlt](#setalt-6)
    * [isChecked](#ischecked-6)
    * [isDisabled](#isdisabled-6)
    * [setDisabled](#setdisabled-6)
    * [getSize](#getsize-6)
    * [setSize](#setsize-6)
    * [getSrc](#getsrc-6)
    * [setSrc](#setsrc-6)
    * [getStep](#getstep-6)
    * [setStep](#setstep-6)
    * [getWidth](#getwidth-7)
    * [setWidth](#setwidth-7)
    * [getHeight](#getheight-7)
    * [setHeight](#setheight-7)
    * [sanitizeID](#sanitizeid-18)
    * [sanitizeName](#sanitizename-18)
    * [matchElementName](#matchelementname-18)
    * [extractNames](#extractnames-18)
    * [extractAncestorName](#extractancestorname-18)
    * [extractAncestorIndex](#extractancestorindex-18)
    * [extractGroupNames](#extractgroupnames-18)
    * [parse](#parse-18)
    * [reset](#reset-18)
    * [clearError](#clearerror-18)
    * [validate](#validate-18)
    * [setLabel](#setlabel-18)
    * [getLabel](#getlabel-18)
    * [setDescription](#setdescription-18)
    * [getDescription](#getdescription-18)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-18)
    * [output](#output-18)
    * [formatErrorMessageOutput](#formaterrormessageoutput-18)
    * [isSingle](#issingle-18)
    * [setSingle](#setsingle-18)
    * [getIndex](#getindex-18)
    * [setIndex](#setindex-18)
    * [setName](#setname-46)
    * [getID](#getid-18)
    * [getDefaultValue](#getdefaultvalue-18)
    * [hasParent](#hasparent-18)
    * [setParentName](#setparentname-18)
    * [getParentName](#getparentname-18)
    * [getValidationMethod](#getvalidationmethod-18)
    * [setValidationMethod](#setvalidationmethod-18)
    * [getErrorMessage](#geterrormessage-18)
    * [hasError](#haserror-18)
    * [setErrorMessage](#seterrormessage-18)
    * [getName](#getname-59)
* [WPAttachmentUtil](#wpattachmentutil)
    * [uploadAttachment](#uploadattachment)
    * [uploadAttachmentFromByteArray](#uploadattachmentfrombytearray)
    * [uploadAttachmentFromData](#uploadattachmentfromdata)
* [WPColorPickerFormInput](#wpcolorpickerforminput)
    * [__construct](#__construct-75)
    * [formatOutput](#formatoutput-19)
    * [getElementName](#getelementname-19)
    * [formatFormElementOutput](#formatformelementoutput-19)
    * [getFormElementAttributes](#getformelementattributes-19)
    * [formatHeaderOutput](#formatheaderoutput-19)
    * [formatFooterOutput](#formatfooteroutput-19)
    * [setValue](#setvalue-21)
    * [getType](#gettype-7)
    * [setType](#settype-7)
    * [isReadOnly](#isreadonly-7)
    * [setReadOnly](#setreadonly-7)
    * [getPlaceholder](#getplaceholder-7)
    * [setPlaceholder](#setplaceholder-7)
    * [getAccept](#getaccept-7)
    * [setAccept](#setaccept-7)
    * [isAutocomplete](#isautocomplete-7)
    * [setAutocomplete](#setautocomplete-7)
    * [getSubmittedFile](#getsubmittedfile-7)
    * [isAutofocus](#isautofocus-7)
    * [setAutofocus](#setautofocus-7)
    * [getMin](#getmin-7)
    * [setMin](#setmin-7)
    * [getMax](#getmax-7)
    * [setMax](#setmax-7)
    * [getMaxlength](#getmaxlength-7)
    * [setMaxlength](#setmaxlength-7)
    * [isMultiple](#ismultiple-7)
    * [setMultiple](#setmultiple-7)
    * [getPattern](#getpattern-7)
    * [setPattern](#setpattern-7)
    * [isRequired](#isrequired-7)
    * [setRequired](#setrequired-7)
    * [getAlt](#getalt-7)
    * [setAlt](#setalt-7)
    * [isChecked](#ischecked-7)
    * [isDisabled](#isdisabled-7)
    * [setDisabled](#setdisabled-7)
    * [getSize](#getsize-7)
    * [setSize](#setsize-7)
    * [getSrc](#getsrc-7)
    * [setSrc](#setsrc-7)
    * [getStep](#getstep-7)
    * [setStep](#setstep-7)
    * [getWidth](#getwidth-8)
    * [setWidth](#setwidth-8)
    * [getHeight](#getheight-8)
    * [setHeight](#setheight-8)
    * [sanitizeID](#sanitizeid-19)
    * [sanitizeName](#sanitizename-19)
    * [matchElementName](#matchelementname-19)
    * [extractNames](#extractnames-19)
    * [extractAncestorName](#extractancestorname-19)
    * [extractAncestorIndex](#extractancestorindex-19)
    * [extractGroupNames](#extractgroupnames-19)
    * [parse](#parse-19)
    * [reset](#reset-19)
    * [clearError](#clearerror-19)
    * [validate](#validate-19)
    * [setLabel](#setlabel-19)
    * [getLabel](#getlabel-19)
    * [setDescription](#setdescription-19)
    * [getDescription](#getdescription-19)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-19)
    * [output](#output-19)
    * [formatErrorMessageOutput](#formaterrormessageoutput-19)
    * [isSingle](#issingle-19)
    * [setSingle](#setsingle-19)
    * [getIndex](#getindex-19)
    * [setIndex](#setindex-19)
    * [setName](#setname-47)
    * [getID](#getid-19)
    * [getValue](#getvalue-21)
    * [getDefaultValue](#getdefaultvalue-19)
    * [setDefaultValue](#setdefaultvalue-19)
    * [hasParent](#hasparent-19)
    * [setParentName](#setparentname-19)
    * [getParentName](#getparentname-19)
    * [getValidationMethod](#getvalidationmethod-19)
    * [setValidationMethod](#setvalidationmethod-19)
    * [getErrorMessage](#geterrormessage-19)
    * [hasError](#haserror-19)
    * [setErrorMessage](#seterrormessage-19)
    * [getName](#getname-60)
* [WPEditorFormInput](#wpeditorforminput)
    * [__construct](#__construct-76)
    * [formatFormElementOutput](#formatformelementoutput-20)
    * [getFormElementAttributes](#getformelementattributes-20)
    * [getRows](#getrows-1)
    * [setRows](#setrows-1)
    * [formatOutput](#formatoutput-20)
    * [getElementName](#getelementname-20)
    * [formatHeaderOutput](#formatheaderoutput-20)
    * [formatFooterOutput](#formatfooteroutput-20)
    * [setValue](#setvalue-22)
    * [getType](#gettype-8)
    * [setType](#settype-8)
    * [isReadOnly](#isreadonly-8)
    * [setReadOnly](#setreadonly-8)
    * [getPlaceholder](#getplaceholder-8)
    * [setPlaceholder](#setplaceholder-8)
    * [getAccept](#getaccept-8)
    * [setAccept](#setaccept-8)
    * [isAutocomplete](#isautocomplete-8)
    * [setAutocomplete](#setautocomplete-8)
    * [getSubmittedFile](#getsubmittedfile-8)
    * [isAutofocus](#isautofocus-8)
    * [setAutofocus](#setautofocus-8)
    * [getMin](#getmin-8)
    * [setMin](#setmin-8)
    * [getMax](#getmax-8)
    * [setMax](#setmax-8)
    * [getMaxlength](#getmaxlength-8)
    * [setMaxlength](#setmaxlength-8)
    * [isMultiple](#ismultiple-8)
    * [setMultiple](#setmultiple-8)
    * [getPattern](#getpattern-8)
    * [setPattern](#setpattern-8)
    * [isRequired](#isrequired-8)
    * [setRequired](#setrequired-8)
    * [getAlt](#getalt-8)
    * [setAlt](#setalt-8)
    * [isChecked](#ischecked-8)
    * [isDisabled](#isdisabled-8)
    * [setDisabled](#setdisabled-8)
    * [getSize](#getsize-8)
    * [setSize](#setsize-8)
    * [getSrc](#getsrc-8)
    * [setSrc](#setsrc-8)
    * [getStep](#getstep-8)
    * [setStep](#setstep-8)
    * [getWidth](#getwidth-9)
    * [setWidth](#setwidth-9)
    * [getHeight](#getheight-9)
    * [setHeight](#setheight-9)
    * [sanitizeID](#sanitizeid-20)
    * [sanitizeName](#sanitizename-20)
    * [matchElementName](#matchelementname-20)
    * [extractNames](#extractnames-20)
    * [extractAncestorName](#extractancestorname-20)
    * [extractAncestorIndex](#extractancestorindex-20)
    * [extractGroupNames](#extractgroupnames-20)
    * [parse](#parse-20)
    * [reset](#reset-20)
    * [clearError](#clearerror-20)
    * [validate](#validate-20)
    * [setLabel](#setlabel-20)
    * [getLabel](#getlabel-20)
    * [setDescription](#setdescription-20)
    * [getDescription](#getdescription-20)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-20)
    * [output](#output-20)
    * [formatErrorMessageOutput](#formaterrormessageoutput-20)
    * [isSingle](#issingle-20)
    * [setSingle](#setsingle-20)
    * [getIndex](#getindex-20)
    * [setIndex](#setindex-20)
    * [setName](#setname-48)
    * [getID](#getid-20)
    * [getValue](#getvalue-22)
    * [getDefaultValue](#getdefaultvalue-20)
    * [setDefaultValue](#setdefaultvalue-20)
    * [hasParent](#hasparent-20)
    * [setParentName](#setparentname-20)
    * [getParentName](#getparentname-20)
    * [getValidationMethod](#getvalidationmethod-20)
    * [setValidationMethod](#setvalidationmethod-20)
    * [getErrorMessage](#geterrormessage-20)
    * [hasError](#haserror-20)
    * [setErrorMessage](#seterrormessage-20)
    * [getName](#getname-61)
    * [getArgs](#getargs-3)
    * [setArgs](#setargs-3)
* [WPUtil](#wputil)
    * [formatPageTitle](#formatpagetitle)
    * [formatDate](#formatdate)

## ActionCommand





* Full name: \tutomvc\wp\core\controller\command\ActionCommand
* Parent class: \tutomvc\wp\core\controller\command\Command


### register

Override.

```php
ActionCommand::register(  )
```







---

### execute

Override.

```php
ActionCommand::execute(  )
```







---

### remove



```php
ActionCommand::remove(  )
```







---

### setName



```php
ActionCommand::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
ActionCommand::getName(  )
```







---

### setExecutionLimit



```php
ActionCommand::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
ActionCommand::getExecutionLimit(  )
```







---

### getExecutionCount



```php
ActionCommand::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
ActionCommand::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
ActionCommand::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
ActionCommand::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
ActionCommand::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
ActionCommand::onRegister(  )
```







---

### getFacadeKey



```php
ActionCommand::getFacadeKey(  ): mixed
```







---

### __construct



```php
ActionCommand::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

## AddMetaBoxesAction





* Full name: \tutomvc\wp\metabox\AddMetaBoxesAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
AddMetaBoxesAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
AddMetaBoxesAction::register(  )
```







---

### remove



```php
AddMetaBoxesAction::remove(  )
```







---

### execute



```php
AddMetaBoxesAction::execute(  )
```







---

### setName



```php
AddMetaBoxesAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
AddMetaBoxesAction::getName(  )
```







---

### setExecutionLimit



```php
AddMetaBoxesAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
AddMetaBoxesAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
AddMetaBoxesAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
AddMetaBoxesAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
AddMetaBoxesAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
AddMetaBoxesAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
AddMetaBoxesAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
AddMetaBoxesAction::onRegister(  )
```







---

### getFacadeKey



```php
AddMetaBoxesAction::getFacadeKey(  ): mixed
```







---

## AdminEnqueueScriptsAction





* Full name: \tutomvc\wp\metabox\AdminEnqueueScriptsAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
AdminEnqueueScriptsAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
AdminEnqueueScriptsAction::register(  )
```







---

### remove



```php
AdminEnqueueScriptsAction::remove(  )
```







---

### execute



```php
AdminEnqueueScriptsAction::execute(  )
```







---

### setName



```php
AdminEnqueueScriptsAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
AdminEnqueueScriptsAction::getName(  )
```







---

### setExecutionLimit



```php
AdminEnqueueScriptsAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
AdminEnqueueScriptsAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
AdminEnqueueScriptsAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
AdminEnqueueScriptsAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
AdminEnqueueScriptsAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
AdminEnqueueScriptsAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
AdminEnqueueScriptsAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
AdminEnqueueScriptsAction::onRegister(  )
```







---

### getFacadeKey



```php
AdminEnqueueScriptsAction::getFacadeKey(  ): mixed
```







---

## AdminEnqueueScriptsAction





* Full name: \tutomvc\wp\system\controller\actions\AdminEnqueueScriptsAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
AdminEnqueueScriptsAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
AdminEnqueueScriptsAction::register(  )
```







---

### remove



```php
AdminEnqueueScriptsAction::remove(  )
```







---

### execute



```php
AdminEnqueueScriptsAction::execute(  )
```







---

### setName



```php
AdminEnqueueScriptsAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
AdminEnqueueScriptsAction::getName(  )
```







---

### setExecutionLimit



```php
AdminEnqueueScriptsAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
AdminEnqueueScriptsAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
AdminEnqueueScriptsAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
AdminEnqueueScriptsAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
AdminEnqueueScriptsAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
AdminEnqueueScriptsAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
AdminEnqueueScriptsAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
AdminEnqueueScriptsAction::onRegister(  )
```







---

### getFacadeKey



```php
AdminEnqueueScriptsAction::getFacadeKey(  ): mixed
```







---

## AdminInitAction





* Full name: \tutomvc\wp\metabox\AdminInitAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
AdminInitAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
AdminInitAction::register(  )
```







---

### remove



```php
AdminInitAction::remove(  )
```







---

### execute



```php
AdminInitAction::execute(  )
```







---

### setName



```php
AdminInitAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
AdminInitAction::getName(  )
```







---

### setExecutionLimit



```php
AdminInitAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
AdminInitAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
AdminInitAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
AdminInitAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
AdminInitAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
AdminInitAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
AdminInitAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
AdminInitAction::onRegister(  )
```







---

### getFacadeKey



```php
AdminInitAction::getFacadeKey(  ): mixed
```







---

## AdminInitAction





* Full name: \tutomvc\wp\settings\AdminInitAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
AdminInitAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
AdminInitAction::register(  )
```







---

### remove



```php
AdminInitAction::remove(  )
```







---

### execute



```php
AdminInitAction::execute(  )
```







---

### setName



```php
AdminInitAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
AdminInitAction::getName(  )
```







---

### setExecutionLimit



```php
AdminInitAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
AdminInitAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
AdminInitAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
AdminInitAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
AdminInitAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
AdminInitAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
AdminInitAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
AdminInitAction::onRegister(  )
```







---

### getFacadeKey



```php
AdminInitAction::getFacadeKey(  ): mixed
```







---

## AdminMenuAction





* Full name: \tutomvc\wp\adminmenu\controller\AdminMenuAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
AdminMenuAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
AdminMenuAction::register(  )
```







---

### remove



```php
AdminMenuAction::remove(  )
```







---

### execute



```php
AdminMenuAction::execute(  )
```







---

### setName



```php
AdminMenuAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
AdminMenuAction::getName(  )
```







---

### setExecutionLimit



```php
AdminMenuAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
AdminMenuAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
AdminMenuAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
AdminMenuAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
AdminMenuAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
AdminMenuAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
AdminMenuAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
AdminMenuAction::onRegister(  )
```







---

### getFacadeKey



```php
AdminMenuAction::getFacadeKey(  ): mixed
```







---

## AdminMenuModule





* Full name: \tutomvc\wp\adminmenu\AdminMenuModule


### addPage



```php
AdminMenuModule::addPage( \tutomvc\wp\adminmenu\model\AdminMenuPage $adminMenuPage )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$adminMenuPage` | **\tutomvc\wp\adminmenu\model\AdminMenuPage** |  |




---

### addPageToNetwork



```php
AdminMenuModule::addPageToNetwork( \tutomvc\wp\adminmenu\model\AdminMenuPage $adminMenuPage )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$adminMenuPage` | **\tutomvc\wp\adminmenu\model\AdminMenuPage** |  |




---

### getNetworkProxy



```php
AdminMenuModule::getNetworkProxy(  ): \tutomvc\wp\adminmenu\model\NetworkAdminMenuPageProxy
```



* This method is **static**.



---

### getProxy



```php
AdminMenuModule::getProxy(  ): \tutomvc\wp\adminmenu\model\AdminMenuPageProxy
```



* This method is **static**.



---

### getInstance



```php
AdminMenuModule::getInstance(  ): \tutomvc\wp\adminmenu\AdminMenuModuleFacade
```



* This method is **static**.



---

## AdminMenuModuleFacade

Class Facade



* Full name: \tutomvc\wp\adminmenu\AdminMenuModuleFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
AdminMenuModuleFacade::__construct(  )
```







---

### prepModel

Override.

```php
AdminMenuModuleFacade::prepModel(  )
```







---

### prepController

Override.

```php
AdminMenuModuleFacade::prepController(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
AdminMenuModuleFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
AdminMenuModuleFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
AdminMenuModuleFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
AdminMenuModuleFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
AdminMenuModuleFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
AdminMenuModuleFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
AdminMenuModuleFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
AdminMenuModuleFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
AdminMenuModuleFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
AdminMenuModuleFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
AdminMenuModuleFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
AdminMenuModuleFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
AdminMenuModuleFacade::getKey(  )
```







---

### setURL



```php
AdminMenuModuleFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
AdminMenuModuleFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
AdminMenuModuleFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
AdminMenuModuleFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
AdminMenuModuleFacade::onRegister(  )
```







---

### getCacheDriver



```php
AdminMenuModuleFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
AdminMenuModuleFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

## AdminMenuPage





* Full name: \tutomvc\wp\adminmenu\model\AdminMenuPage

**See Also:**

* https://developer.wordpress.org/reference/functions/add_menu_page/ 

### __construct



```php
AdminMenuPage::__construct(  $pageTitle,  $menuTitle,  $capability,  $menuSlug,  $parentSlug = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pageTitle` | **** |  |
| `$menuTitle` | **** |  |
| `$capability` | **** |  |
| `$menuSlug` | **** |  |
| `$parentSlug` | **** |  |




---

### render



```php
AdminMenuPage::render(  )
```







---

### isSubmenuPage



```php
AdminMenuPage::isSubmenuPage(  )
```







---

### getPageTitle



```php
AdminMenuPage::getPageTitle(  ): string
```







---

### setPageTitle



```php
AdminMenuPage::setPageTitle( string $pageTitle )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pageTitle` | **string** |  |




---

### getMenuTitle



```php
AdminMenuPage::getMenuTitle(  ): string
```







---

### setMenuTitle



```php
AdminMenuPage::setMenuTitle( string $menuTitle )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$menuTitle` | **string** |  |




---

### getCapability



```php
AdminMenuPage::getCapability(  ): string
```







---

### setCapability



```php
AdminMenuPage::setCapability( string $capability )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$capability` | **string** |  |




---

### getMenuSlug



```php
AdminMenuPage::getMenuSlug(  ): string
```







---

### setMenuSlug



```php
AdminMenuPage::setMenuSlug( string $menuSlug )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$menuSlug` | **string** |  |




---

### getIconURL



```php
AdminMenuPage::getIconURL(  ): string
```







---

### setIconURL

Only for root menu pages without parents.

```php
AdminMenuPage::setIconURL( string $iconURL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$iconURL` | **string** |  |




---

### getPosition



```php
AdminMenuPage::getPosition(  ): string
```







---

### setPosition

* Only for root menu pages without parents.

```php
AdminMenuPage::setPosition( string $position )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$position` | **string** |  |




---

### getParentSlug



```php
AdminMenuPage::getParentSlug(  ): string
```







---

### setParentSlug



```php
AdminMenuPage::setParentSlug( string $parentSlug )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentSlug` | **string** |  |




---

## AdminMenuPageProxy





* Full name: \tutomvc\wp\adminmenu\model\AdminMenuPageProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
AdminMenuPageProxy::__construct(  )
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
AdminMenuPageProxy::onRegister(  )
```







---

### add



```php
AdminMenuPageProxy::add( mixed $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **mixed** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### delete



```php
AdminMenuPageProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
AdminMenuPageProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
AdminMenuPageProxy::count(  )
```







---

### get



```php
AdminMenuPageProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
AdminMenuPageProxy::getMap(  )
```







---

### getName



```php
AdminMenuPageProxy::getName(  )
```







---

### initializeFacadeKey



```php
AdminMenuPageProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
AdminMenuPageProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
AdminMenuPageProxy::getFacadeKey(  ): mixed
```







---

## AdminNoticesAction





* Full name: \tutomvc\wp\notification\AdminNoticesAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
AdminNoticesAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
AdminNoticesAction::register(  )
```







---

### remove



```php
AdminNoticesAction::remove(  )
```







---

### execute



```php
AdminNoticesAction::execute(  )
```







---

### setName



```php
AdminNoticesAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
AdminNoticesAction::getName(  )
```







---

### setExecutionLimit



```php
AdminNoticesAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
AdminNoticesAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
AdminNoticesAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
AdminNoticesAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
AdminNoticesAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
AdminNoticesAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
AdminNoticesAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
AdminNoticesAction::onRegister(  )
```







---

### getFacadeKey



```php
AdminNoticesAction::getFacadeKey(  ): mixed
```







---

### hasExecuted



```php
AdminNoticesAction::hasExecuted(  )
```



* This method is **static**.



---

## AjaxCommand





* Full name: \tutomvc\wp\core\controller\command\AjaxCommand
* Parent class: \tutomvc\wp\core\controller\command\Command


### register

Override.

```php
AjaxCommand::register(  )
```







---

### execute

Override.

```php
AjaxCommand::execute(  )
```







---

### remove



```php
AjaxCommand::remove(  )
```







---

### setName



```php
AjaxCommand::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
AjaxCommand::getName(  )
```







---

### setExecutionLimit



```php
AjaxCommand::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
AjaxCommand::getExecutionLimit(  )
```







---

### getExecutionCount



```php
AjaxCommand::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
AjaxCommand::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
AjaxCommand::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
AjaxCommand::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
AjaxCommand::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
AjaxCommand::onRegister(  )
```







---

### getFacadeKey



```php
AjaxCommand::getFacadeKey(  ): mixed
```







---

## ArrayUtil





* Full name: \tutomvc\core\utils\ArrayUtil


### usortByDirectoryDepth



```php
ArrayUtil::usortByDirectoryDepth(  $a,  $b )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$a` | **** |  |
| `$b` | **** |  |




---

## CacheableProxy





* Full name: \tutomvc\wp\core\model\proxy\CacheableProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
CacheableProxy::__construct(  $name = NULL,  $cacheExpirationTimeInSeconds )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |
| `$cacheExpirationTimeInSeconds` | **** |  |




---

### onRegister

Called by the framework when registered and in the facade scope.

```php
CacheableProxy::onRegister(  )
```







---

### add



```php
CacheableProxy::add( mixed $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **mixed** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### delete



```php
CacheableProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
CacheableProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
CacheableProxy::count(  )
```







---

### get



```php
CacheableProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
CacheableProxy::getMap(  )
```







---

### getName



```php
CacheableProxy::getName(  )
```







---

### initializeFacadeKey



```php
CacheableProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
CacheableProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
CacheableProxy::getFacadeKey(  ): mixed
```







---

### clear



```php
CacheableProxy::clear(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### clearAll



```php
CacheableProxy::clearAll(  )
```







---

### setCacheExpirationTimeInSeconds



```php
CacheableProxy::setCacheExpirationTimeInSeconds( integer $cacheExpirationTimeInSeconds )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheExpirationTimeInSeconds` | **integer** |  |




---

### getCacheExpirationTimeInSeconds



```php
CacheableProxy::getCacheExpirationTimeInSeconds(  ): integer
```







---

### getCacheGroupName



```php
CacheableProxy::getCacheGroupName(  )
```







---

### getCacheDriver



```php
CacheableProxy::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

## CheckBoxFormInput

HTML element "input"



* Full name: \tutomvc\core\form\inputs\CheckBoxFormInput
* Parent class: \tutomvc\core\form\inputs\FormInput


### __construct



```php
CheckBoxFormInput::__construct( string $name,  $title,  $description = NULL,  $readonly = FALSE )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **** |  |
| `$description` | **** |  |
| `$readonly` | **** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
CheckBoxFormInput::formatOutput(  ): string
```







---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
CheckBoxFormInput::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
CheckBoxFormInput::formatFormElementOutput(  ): string
```







---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
CheckBoxFormInput::getFormElementAttributes(  ): array
```







---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
CheckBoxFormInput::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
CheckBoxFormInput::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### setValue

The value.

```php
CheckBoxFormInput::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getType



```php
CheckBoxFormInput::getType(  ): string
```







---

### setType

The type-attr of the element.

```php
CheckBoxFormInput::setType( string $type ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** |  |




---

### isReadOnly



```php
CheckBoxFormInput::isReadOnly(  ): boolean
```







---

### setReadOnly

Will add the readonly-attr.

```php
CheckBoxFormInput::setReadOnly( boolean $readOnly ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$readOnly` | **boolean** |  |




---

### getPlaceholder



```php
CheckBoxFormInput::getPlaceholder(  ): string
```







---

### setPlaceholder

Will add the placeholder-attr.

```php
CheckBoxFormInput::setPlaceholder( string $placeholder ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$placeholder` | **string** |  |




---

### getAccept



```php
CheckBoxFormInput::getAccept(  ): mixed
```







---

### setAccept

Specifies the types of files acceptable. Only if type is set to "file".

```php
CheckBoxFormInput::setAccept( string $accept ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$accept` | **string** | file_extension &#124; audio/* video/* image/* &#124; media_type |




---

### isAutocomplete



```php
CheckBoxFormInput::isAutocomplete(  ): boolean
```







---

### setAutocomplete

Will add the autocomplete-attr.

```php
CheckBoxFormInput::setAutocomplete( boolean $autocomplete ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autocomplete` | **boolean** |  |




---

### getSubmittedFile

Look for the element name in $_FILES IF this is a file-input-type.

```php
CheckBoxFormInput::getSubmittedFile(  ): null|array
```







---

### isAutofocus



```php
CheckBoxFormInput::isAutofocus(  ): boolean
```







---

### setAutofocus

Will add the autofocus-attr.

```php
CheckBoxFormInput::setAutofocus( boolean $autofocus ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autofocus` | **boolean** |  |




---

### getMin



```php
CheckBoxFormInput::getMin(  ): mixed
```







---

### setMin

Will add the min-attr for date- and number-type.

```php
CheckBoxFormInput::setMin( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $min ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMax



```php
CheckBoxFormInput::getMax(  ): mixed
```







---

### setMax

Will add the max-attr for date- and number-type.

```php
CheckBoxFormInput::setMax( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $max ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$max` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMaxlength



```php
CheckBoxFormInput::getMaxlength(  ): mixed
```







---

### setMaxlength

Will add the maxlength-attr.

```php
CheckBoxFormInput::setMaxlength( \tutomvc\core\form\inputs\number $maxlength ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$maxlength` | **\tutomvc\core\form\inputs\number** |  |




---

### isMultiple



```php
CheckBoxFormInput::isMultiple(  ): mixed
```







---

### setMultiple

Will add the multiple-attr and manipulate {@link setSingle}

```php
CheckBoxFormInput::setMultiple( boolean $multiple ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$multiple` | **boolean** |  |




---

### getPattern



```php
CheckBoxFormInput::getPattern(  ): mixed
```







---

### setPattern

Will add the pattern-attr.

```php
CheckBoxFormInput::setPattern( \tutomvc\core\form\inputs\regexp $pattern ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pattern` | **\tutomvc\core\form\inputs\regexp** |  |




---

### isRequired



```php
CheckBoxFormInput::isRequired(  ): boolean
```







---

### setRequired

Will add the required-attr.

```php
CheckBoxFormInput::setRequired( boolean $required ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$required` | **boolean** |  |




---

### getAlt



```php
CheckBoxFormInput::getAlt(  ): mixed
```







---

### setAlt

Specifies an alternate text for images (only for type="image")

```php
CheckBoxFormInput::setAlt( string $alt ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$alt` | **string** |  |




---

### isChecked

For checkboxes.

```php
CheckBoxFormInput::isChecked(  ): boolean
```







---

### isDisabled



```php
CheckBoxFormInput::isDisabled(  ): boolean
```







---

### setDisabled

Will add the disabled-attr.

```php
CheckBoxFormInput::setDisabled( boolean $disabled ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$disabled` | **boolean** |  |




---

### getSize



```php
CheckBoxFormInput::getSize(  ): \tutomvc\core\form\inputs\number
```







---

### setSize

Specifies the width, in characters.

```php
CheckBoxFormInput::setSize( \tutomvc\core\form\inputs\number $size ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **\tutomvc\core\form\inputs\number** |  |




---

### getSrc



```php
CheckBoxFormInput::getSrc(  ): string|null
```







---

### setSrc

Specifies the URL of the image to use as a submit button (only for type="image")
Will add the src-attr.

```php
CheckBoxFormInput::setSrc( string $src ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** |  |




---

### getStep



```php
CheckBoxFormInput::getStep(  ): mixed
```







---

### setStep

Specifies the legal number intervals for an input field.

```php
CheckBoxFormInput::setStep( mixed $step ): $this
```

Will add the step-attr.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$step` | **mixed** |  |




---

### getWidth



```php
CheckBoxFormInput::getWidth(  ): mixed
```







---

### setWidth

Specifies the width of an input-element (only for type="image")
Will add the width-attr.

```php
CheckBoxFormInput::setWidth( mixed $width ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **mixed** | Pixels |




---

### getHeight



```php
CheckBoxFormInput::getHeight(  ): mixed
```







---

### setHeight

Specifies the height of an input-element (only for type="image")
Will add the height-attr.

```php
CheckBoxFormInput::setHeight( mixed $height ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **mixed** | Pixels |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
CheckBoxFormInput::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
CheckBoxFormInput::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
CheckBoxFormInput::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
CheckBoxFormInput::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
CheckBoxFormInput::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
CheckBoxFormInput::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
CheckBoxFormInput::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
CheckBoxFormInput::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
CheckBoxFormInput::reset(  )
```







---

### clearError

Removes error message for user.

```php
CheckBoxFormInput::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
CheckBoxFormInput::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
CheckBoxFormInput::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
CheckBoxFormInput::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
CheckBoxFormInput::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
CheckBoxFormInput::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributesAsString



```php
CheckBoxFormInput::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
CheckBoxFormInput::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
CheckBoxFormInput::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
CheckBoxFormInput::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
CheckBoxFormInput::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
CheckBoxFormInput::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
CheckBoxFormInput::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
CheckBoxFormInput::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
CheckBoxFormInput::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getValue



```php
CheckBoxFormInput::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getDefaultValue



```php
CheckBoxFormInput::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
CheckBoxFormInput::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
CheckBoxFormInput::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
CheckBoxFormInput::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
CheckBoxFormInput::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getValidationMethod



```php
CheckBoxFormInput::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
CheckBoxFormInput::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
CheckBoxFormInput::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
CheckBoxFormInput::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
CheckBoxFormInput::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
CheckBoxFormInput::getName(  ): string
```







---

## ClearPageCacheAction





* Full name: \tutomvc\wp\pagecache\controller\actions\ClearPageCacheAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
ClearPageCacheAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
ClearPageCacheAction::register(  )
```







---

### remove



```php
ClearPageCacheAction::remove(  )
```







---

### execute



```php
ClearPageCacheAction::execute(  )
```







---

### setName



```php
ClearPageCacheAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
ClearPageCacheAction::getName(  )
```







---

### setExecutionLimit



```php
ClearPageCacheAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
ClearPageCacheAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
ClearPageCacheAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
ClearPageCacheAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
ClearPageCacheAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
ClearPageCacheAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
ClearPageCacheAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister



```php
ClearPageCacheAction::onRegister(  )
```







---

### getFacadeKey



```php
ClearPageCacheAction::getFacadeKey(  ): mixed
```







---

## Command





* Full name: \tutomvc\wp\core\controller\command\Command
* Parent class: \tutomvc\wp\core\CoreClass


### initializeFacadeKey



```php
Command::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
Command::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
Command::onRegister(  )
```







---

### getFacadeKey



```php
Command::getFacadeKey(  ): mixed
```







---

### register

Override.

```php
Command::register(  )
```







---

### execute

Override.

```php
Command::execute(  )
```







---

### remove



```php
Command::remove(  )
```







---

### setName



```php
Command::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
Command::getName(  )
```







---

### setExecutionLimit



```php
Command::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
Command::getExecutionLimit(  )
```







---

### getExecutionCount



```php
Command::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
Command::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
Command::onBeforeExecution(  )
```







---

## Controller





* Full name: \tutomvc\wp\core\controller\Controller


### __construct



```php
Controller::__construct(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getInstance



```php
Controller::getInstance(  $key )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### registerCommand



```php
Controller::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### removeCommand



```php
Controller::removeCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### getCommand



```php
Controller::getCommand( string $commandName ): \tutomvc\wp\core\controller\command\Command|NULL
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
Controller::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

## CoreClass





* Full name: \tutomvc\wp\core\CoreClass


### initializeFacadeKey



```php
CoreClass::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
CoreClass::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
CoreClass::onRegister(  )
```







---

### getFacadeKey



```php
CoreClass::getFacadeKey(  ): mixed
```







---

## ExampleFissileFormGroup

FissileFormGroup is a FormGroup that can clone itself - like a fission - but without factoring more instances of the same class.

FissileFormGroup just clones the value map.

* Full name: \tutomvc\examples\form\groups\ExampleFissileFormGroup
* Parent class: \tutomvc\core\form\groups\FissileFormGroup


### __construct



```php
ExampleFissileFormGroup::__construct(  )
```







---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
ExampleFissileFormGroup::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### resetFissions



```php
ExampleFissileFormGroup::resetFissions(  )
```







---

### count



```php
ExampleFissileFormGroup::count(  )
```







---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
ExampleFissileFormGroup::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\{@link - getElementName}

---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
ExampleFissileFormGroup::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### switchToFission



```php
ExampleFissileFormGroup::switchToFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
ExampleFissileFormGroup::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
ExampleFissileFormGroup::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
ExampleFissileFormGroup::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
ExampleFissileFormGroup::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### hasReachedMax



```php
ExampleFissileFormGroup::hasReachedMax(  )
```







---

### setSingle

Whether this form element just contains a single input of data.

```php
ExampleFissileFormGroup::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getMaximumFissions



```php
ExampleFissileFormGroup::getMaximumFissions(  ): integer
```







---

### setMaximumFissions

Max amount of duplications.

```php
ExampleFissileFormGroup::setMaximumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### getMinimumFissions



```php
ExampleFissileFormGroup::getMinimumFissions(  ): integer
```







---

### setMinimumFissions

Minimum amount of duplications.

```php
ExampleFissileFormGroup::setMinimumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### setCurrentValueToFission

Set current value to fissions at the specified index.

```php
ExampleFissileFormGroup::setCurrentValueToFission( null|integer $atIndex = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$atIndex` | **null&#124;integer** | Current index if NULL |




---

### setValueByFission



```php
ExampleFissileFormGroup::setValueByFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### setFissionsValue



```php
ExampleFissileFormGroup::setFissionsValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getFissionsValue



```php
ExampleFissileFormGroup::getFissionsValue(  $call_user_func = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
ExampleFissileFormGroup::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getFissionsValueFlatten



```php
ExampleFissileFormGroup::getFissionsValueFlatten( callable|null $call_user_func = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getFissionValueAt



```php
ExampleFissileFormGroup::getFissionValueAt(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### getErrors

Returns nested array of errors.

```php
ExampleFissileFormGroup::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### addFormElement



```php
ExampleFissileFormGroup::addFormElement( \tutomvc\core\form\FormElement $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
ExampleFissileFormGroup::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
ExampleFissileFormGroup::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### formatRootElementName



```php
ExampleFissileFormGroup::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
ExampleFissileFormGroup::formatFormElementOutput(  ): string
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
ExampleFissileFormGroup::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### reset

Resets value and clear errors.

```php
ExampleFissileFormGroup::reset(  )
```







---

### clearErrors

Remove errors.

```php
ExampleFissileFormGroup::clearErrors(  )
```







---

### getFlatErrors

Returns flat array of errors.

```php
ExampleFissileFormGroup::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
ExampleFissileFormGroup::getFormElements(  ): array
```







---

### setFormElements



```php
ExampleFissileFormGroup::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
ExampleFissileFormGroup::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
ExampleFissileFormGroup::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### setValue

The value.

```php
ExampleFissileFormGroup::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
ExampleFissileFormGroup::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
ExampleFissileFormGroup::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getNameAsParent



```php
ExampleFissileFormGroup::getNameAsParent(  ): string
```







---

### setParentName

If this form element is nested, it will have a parent name.

```php
ExampleFissileFormGroup::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### setIndex

Will be used if this single is set to false.

```php
ExampleFissileFormGroup::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
ExampleFissileFormGroup::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
ExampleFissileFormGroup::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
ExampleFissileFormGroup::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
ExampleFissileFormGroup::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
ExampleFissileFormGroup::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
ExampleFissileFormGroup::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
ExampleFissileFormGroup::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
ExampleFissileFormGroup::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### clearError

Removes error message for user.

```php
ExampleFissileFormGroup::clearError(  )
```







---

### setLabel

Label / title.

```php
ExampleFissileFormGroup::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
ExampleFissileFormGroup::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
ExampleFissileFormGroup::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
ExampleFissileFormGroup::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
ExampleFissileFormGroup::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
ExampleFissileFormGroup::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
ExampleFissileFormGroup::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
ExampleFissileFormGroup::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
ExampleFissileFormGroup::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### getIndex



```php
ExampleFissileFormGroup::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setName



```php
ExampleFissileFormGroup::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
ExampleFissileFormGroup::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
ExampleFissileFormGroup::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
ExampleFissileFormGroup::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
ExampleFissileFormGroup::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getParentName



```php
ExampleFissileFormGroup::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
ExampleFissileFormGroup::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
ExampleFissileFormGroup::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
ExampleFissileFormGroup::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
ExampleFissileFormGroup::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### setErrorMessage

Error message for the user.

```php
ExampleFissileFormGroup::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
ExampleFissileFormGroup::getName(  ): string
```







---

## ExampleFormGroup

A group of form elements. Can be other FormGroups or FormInputs.



* Full name: \tutomvc\examples\form\groups\ExampleFormGroup
* Parent class: \tutomvc\core\form\groups\FormGroup


### __construct



```php
ExampleFormGroup::__construct(  )
```







---

### addFormElement



```php
ExampleFormGroup::addFormElement( \tutomvc\core\form\FormElement $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
ExampleFormGroup::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
ExampleFormGroup::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
ExampleFormGroup::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\{@link - getElementName}

---

### formatRootElementName



```php
ExampleFormGroup::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
ExampleFormGroup::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
ExampleFormGroup::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
ExampleFormGroup::formatFormElementOutput(  ): string
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
ExampleFormGroup::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### reset

Resets value and clear errors.

```php
ExampleFormGroup::reset(  )
```







---

### clearErrors

Remove errors.

```php
ExampleFormGroup::clearErrors(  )
```







---

### getErrors

Returns nested array of errors.

```php
ExampleFormGroup::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFlatErrors

Returns flat array of errors.

```php
ExampleFormGroup::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
ExampleFormGroup::getFormElements(  ): array
```







---

### setFormElements



```php
ExampleFormGroup::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
ExampleFormGroup::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
ExampleFormGroup::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
ExampleFormGroup::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
ExampleFormGroup::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### setValue

The value.

```php
ExampleFormGroup::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
ExampleFormGroup::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
ExampleFormGroup::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
ExampleFormGroup::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getNameAsParent



```php
ExampleFormGroup::getNameAsParent(  ): string
```







---

### setParentName

If this form element is nested, it will have a parent name.

```php
ExampleFormGroup::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### setIndex

Will be used if this single is set to false.

```php
ExampleFormGroup::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
ExampleFormGroup::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
ExampleFormGroup::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
ExampleFormGroup::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
ExampleFormGroup::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
ExampleFormGroup::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
ExampleFormGroup::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
ExampleFormGroup::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
ExampleFormGroup::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
ExampleFormGroup::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### clearError

Removes error message for user.

```php
ExampleFormGroup::clearError(  )
```







---

### setLabel

Label / title.

```php
ExampleFormGroup::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
ExampleFormGroup::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
ExampleFormGroup::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
ExampleFormGroup::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
ExampleFormGroup::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
ExampleFormGroup::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
ExampleFormGroup::output(  )
```







---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
ExampleFormGroup::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatErrorMessageOutput

Generates div containing error message.

```php
ExampleFormGroup::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
ExampleFormGroup::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
ExampleFormGroup::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
ExampleFormGroup::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setName



```php
ExampleFormGroup::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
ExampleFormGroup::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
ExampleFormGroup::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
ExampleFormGroup::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
ExampleFormGroup::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getParentName



```php
ExampleFormGroup::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
ExampleFormGroup::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
ExampleFormGroup::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
ExampleFormGroup::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
ExampleFormGroup::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### setErrorMessage

Error message for the user.

```php
ExampleFormGroup::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
ExampleFormGroup::getName(  ): string
```







---

### validateEmailFormGroup



```php
ExampleFormGroup::validateEmailFormGroup(  $formElement,  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **** |  |
| `$value` | **** |  |




---

## ExampleMetaBox

FissileFormGroup is a FormGroup that can clone itself - like a fission - but without factoring more instances of the same class.

FissileFormGroup just clones the value map.

* Full name: \tutomvc\wp\metabox\ExampleMetaBox
* Parent class: \tutomvc\wp\metabox\MetaBox


### __construct



```php
ExampleMetaBox::__construct(  )
```







---

### render



```php
ExampleMetaBox::render(  $post,  $metabox )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$post` | **** |  |
| `$metabox` | **** |  |




---

### filter



```php
ExampleMetaBox::filter(  $postID,  $metaKey,  $metaValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |
| `$metaKey` | **** |  |
| `$metaValue` | **** |  |




---

### countFissions



```php
ExampleMetaBox::countFissions(  $postID ): integer
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |




---

### update

Saves current fissions to the WordPress postmeta.

```php
ExampleMetaBox::update(  $postID ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |




---

### clear



```php
ExampleMetaBox::clear(  $postID )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |




---

### getPostTypes



```php
ExampleMetaBox::getPostTypes(  ): array
```







---

### getContext



```php
ExampleMetaBox::getContext(  ): mixed
```







---

### setContext



```php
ExampleMetaBox::setContext( mixed $context )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$context` | **mixed** |  |




---

### getPriority



```php
ExampleMetaBox::getPriority(  ): mixed
```







---

### setPriority



```php
ExampleMetaBox::setPriority( mixed $priority )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **mixed** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
ExampleMetaBox::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### resetFissions



```php
ExampleMetaBox::resetFissions(  )
```







---

### count



```php
ExampleMetaBox::count(  )
```







---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
ExampleMetaBox::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\{@link - getElementName}

---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
ExampleMetaBox::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### switchToFission



```php
ExampleMetaBox::switchToFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
ExampleMetaBox::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
ExampleMetaBox::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
ExampleMetaBox::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
ExampleMetaBox::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### hasReachedMax



```php
ExampleMetaBox::hasReachedMax(  )
```







---

### setSingle

Whether this form element just contains a single input of data.

```php
ExampleMetaBox::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getMaximumFissions



```php
ExampleMetaBox::getMaximumFissions(  ): integer
```







---

### setMaximumFissions

Max amount of duplications.

```php
ExampleMetaBox::setMaximumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### getMinimumFissions



```php
ExampleMetaBox::getMinimumFissions(  ): integer
```







---

### setMinimumFissions

Minimum amount of duplications.

```php
ExampleMetaBox::setMinimumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### setCurrentValueToFission

Set current value to fissions at the specified index.

```php
ExampleMetaBox::setCurrentValueToFission( null|integer $atIndex = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$atIndex` | **null&#124;integer** | Current index if NULL |




---

### setValueByFission



```php
ExampleMetaBox::setValueByFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### setFissionsValue



```php
ExampleMetaBox::setFissionsValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getFissionsValue



```php
ExampleMetaBox::getFissionsValue(  $call_user_func = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
ExampleMetaBox::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getFissionsValueFlatten



```php
ExampleMetaBox::getFissionsValueFlatten( callable|null $call_user_func = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getFissionValueAt



```php
ExampleMetaBox::getFissionValueAt(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### getErrors

Returns nested array of errors.

```php
ExampleMetaBox::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### addFormElement



```php
ExampleMetaBox::addFormElement( \tutomvc\core\form\FormElement $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
ExampleMetaBox::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
ExampleMetaBox::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### formatRootElementName



```php
ExampleMetaBox::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
ExampleMetaBox::formatFormElementOutput(  ): string
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
ExampleMetaBox::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### reset

Resets value and clear errors.

```php
ExampleMetaBox::reset(  )
```







---

### clearErrors

Remove errors.

```php
ExampleMetaBox::clearErrors(  )
```







---

### getFlatErrors

Returns flat array of errors.

```php
ExampleMetaBox::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
ExampleMetaBox::getFormElements(  ): array
```







---

### setFormElements



```php
ExampleMetaBox::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
ExampleMetaBox::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
ExampleMetaBox::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### setValue

The value.

```php
ExampleMetaBox::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
ExampleMetaBox::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
ExampleMetaBox::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getNameAsParent



```php
ExampleMetaBox::getNameAsParent(  ): string
```







---

### setParentName

If this form element is nested, it will have a parent name.

```php
ExampleMetaBox::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### setIndex

Will be used if this single is set to false.

```php
ExampleMetaBox::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
ExampleMetaBox::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
ExampleMetaBox::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
ExampleMetaBox::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
ExampleMetaBox::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
ExampleMetaBox::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
ExampleMetaBox::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
ExampleMetaBox::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
ExampleMetaBox::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### clearError

Removes error message for user.

```php
ExampleMetaBox::clearError(  )
```







---

### setLabel

Label / title.

```php
ExampleMetaBox::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
ExampleMetaBox::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
ExampleMetaBox::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
ExampleMetaBox::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
ExampleMetaBox::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
ExampleMetaBox::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
ExampleMetaBox::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
ExampleMetaBox::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
ExampleMetaBox::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### getIndex



```php
ExampleMetaBox::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setName



```php
ExampleMetaBox::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
ExampleMetaBox::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
ExampleMetaBox::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
ExampleMetaBox::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
ExampleMetaBox::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getParentName



```php
ExampleMetaBox::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
ExampleMetaBox::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
ExampleMetaBox::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
ExampleMetaBox::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
ExampleMetaBox::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### setErrorMessage

Error message for the user.

```php
ExampleMetaBox::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
ExampleMetaBox::getName(  ): string
```







---

## ExampleSelectorFormGroup

A group of form elements. Can be other FormGroups or FormInputs.



* Full name: \tutomvc\examples\form\groups\ExampleSelectorFormGroup
* Parent class: \tutomvc\core\form\groups\FormGroup


### __construct



```php
ExampleSelectorFormGroup::__construct(  )
```







---

### addFormElement



```php
ExampleSelectorFormGroup::addFormElement( \tutomvc\core\form\FormElement $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
ExampleSelectorFormGroup::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
ExampleSelectorFormGroup::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
ExampleSelectorFormGroup::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\{@link - getElementName}

---

### formatRootElementName



```php
ExampleSelectorFormGroup::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
ExampleSelectorFormGroup::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
ExampleSelectorFormGroup::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
ExampleSelectorFormGroup::formatFormElementOutput(  ): string
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
ExampleSelectorFormGroup::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### reset

Resets value and clear errors.

```php
ExampleSelectorFormGroup::reset(  )
```







---

### clearErrors

Remove errors.

```php
ExampleSelectorFormGroup::clearErrors(  )
```







---

### getErrors

Returns nested array of errors.

```php
ExampleSelectorFormGroup::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFlatErrors

Returns flat array of errors.

```php
ExampleSelectorFormGroup::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
ExampleSelectorFormGroup::getFormElements(  ): array
```







---

### setFormElements



```php
ExampleSelectorFormGroup::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
ExampleSelectorFormGroup::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
ExampleSelectorFormGroup::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
ExampleSelectorFormGroup::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
ExampleSelectorFormGroup::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### setValue

The value.

```php
ExampleSelectorFormGroup::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
ExampleSelectorFormGroup::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
ExampleSelectorFormGroup::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
ExampleSelectorFormGroup::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getNameAsParent



```php
ExampleSelectorFormGroup::getNameAsParent(  ): string
```







---

### setParentName

If this form element is nested, it will have a parent name.

```php
ExampleSelectorFormGroup::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### setIndex

Will be used if this single is set to false.

```php
ExampleSelectorFormGroup::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
ExampleSelectorFormGroup::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
ExampleSelectorFormGroup::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
ExampleSelectorFormGroup::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
ExampleSelectorFormGroup::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
ExampleSelectorFormGroup::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
ExampleSelectorFormGroup::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
ExampleSelectorFormGroup::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
ExampleSelectorFormGroup::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
ExampleSelectorFormGroup::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### clearError

Removes error message for user.

```php
ExampleSelectorFormGroup::clearError(  )
```







---

### setLabel

Label / title.

```php
ExampleSelectorFormGroup::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
ExampleSelectorFormGroup::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
ExampleSelectorFormGroup::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
ExampleSelectorFormGroup::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
ExampleSelectorFormGroup::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
ExampleSelectorFormGroup::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
ExampleSelectorFormGroup::output(  )
```







---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
ExampleSelectorFormGroup::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatErrorMessageOutput

Generates div containing error message.

```php
ExampleSelectorFormGroup::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
ExampleSelectorFormGroup::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
ExampleSelectorFormGroup::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
ExampleSelectorFormGroup::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setName



```php
ExampleSelectorFormGroup::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
ExampleSelectorFormGroup::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
ExampleSelectorFormGroup::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
ExampleSelectorFormGroup::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
ExampleSelectorFormGroup::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getParentName



```php
ExampleSelectorFormGroup::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
ExampleSelectorFormGroup::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
ExampleSelectorFormGroup::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
ExampleSelectorFormGroup::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
ExampleSelectorFormGroup::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### setErrorMessage

Error message for the user.

```php
ExampleSelectorFormGroup::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
ExampleSelectorFormGroup::getName(  ): string
```







---

## ExampleSettings

FissileFormGroup is a FormGroup that can clone itself - like a fission - but without factoring more instances of the same class.

FissileFormGroup just clones the value map.

* Full name: \tutomvc\wp\settings\ExampleSettings
* Parent class: \tutomvc\wp\settings\Settings


### __construct



```php
ExampleSettings::__construct(  )
```







---

### register



```php
ExampleSettings::register(  )
```







---

### sanitize

Core function. Runs before data is saved to the database.

```php
ExampleSettings::sanitize(  $value ): array|mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |



**See Also:**

* http://wpseek.com/function/sanitize_option/ 

---

### render



```php
ExampleSettings::render(  $args )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$args` | **** |  |




---

### renderField



```php
ExampleSettings::renderField(  )
```







---

### getPageName



```php
ExampleSettings::getPageName(  ): string
```







---

### setPageName



```php
ExampleSettings::setPageName( string $menuSlug ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$menuSlug` | **string** |  |




---

### isAutoload



```php
ExampleSettings::isAutoload(  ): boolean
```







---

### setAutoload



```php
ExampleSettings::setAutoload( boolean $autoload ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autoload` | **boolean** |  |




---

### getSectionName



```php
ExampleSettings::getSectionName(  ): string
```







---

### getGroupName



```php
ExampleSettings::getGroupName(  ): mixed|string
```







---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
ExampleSettings::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### resetFissions



```php
ExampleSettings::resetFissions(  )
```







---

### count



```php
ExampleSettings::count(  )
```







---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
ExampleSettings::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\{@link - getElementName}

---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
ExampleSettings::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### switchToFission



```php
ExampleSettings::switchToFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
ExampleSettings::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
ExampleSettings::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
ExampleSettings::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
ExampleSettings::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### hasReachedMax



```php
ExampleSettings::hasReachedMax(  )
```







---

### setSingle

Whether this form element just contains a single input of data.

```php
ExampleSettings::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getMaximumFissions



```php
ExampleSettings::getMaximumFissions(  ): integer
```







---

### setMaximumFissions

Max amount of duplications.

```php
ExampleSettings::setMaximumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### getMinimumFissions



```php
ExampleSettings::getMinimumFissions(  ): integer
```







---

### setMinimumFissions

Minimum amount of duplications.

```php
ExampleSettings::setMinimumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### setCurrentValueToFission

Set current value to fissions at the specified index.

```php
ExampleSettings::setCurrentValueToFission( null|integer $atIndex = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$atIndex` | **null&#124;integer** | Current index if NULL |




---

### setValueByFission



```php
ExampleSettings::setValueByFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### setFissionsValue



```php
ExampleSettings::setFissionsValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getFissionsValue



```php
ExampleSettings::getFissionsValue(  $call_user_func = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
ExampleSettings::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getFissionsValueFlatten



```php
ExampleSettings::getFissionsValueFlatten( callable|null $call_user_func = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getFissionValueAt



```php
ExampleSettings::getFissionValueAt(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### getErrors

Returns nested array of errors.

```php
ExampleSettings::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### addFormElement



```php
ExampleSettings::addFormElement( \tutomvc\core\form\FormElement $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
ExampleSettings::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
ExampleSettings::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### formatRootElementName



```php
ExampleSettings::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
ExampleSettings::formatFormElementOutput(  ): string
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
ExampleSettings::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### reset

Resets value and clear errors.

```php
ExampleSettings::reset(  )
```







---

### clearErrors

Remove errors.

```php
ExampleSettings::clearErrors(  )
```







---

### getFlatErrors

Returns flat array of errors.

```php
ExampleSettings::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
ExampleSettings::getFormElements(  ): array
```







---

### setFormElements



```php
ExampleSettings::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
ExampleSettings::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
ExampleSettings::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### setValue

The value.

```php
ExampleSettings::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
ExampleSettings::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
ExampleSettings::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getNameAsParent



```php
ExampleSettings::getNameAsParent(  ): string
```







---

### setParentName

If this form element is nested, it will have a parent name.

```php
ExampleSettings::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### setIndex

Will be used if this single is set to false.

```php
ExampleSettings::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
ExampleSettings::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
ExampleSettings::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
ExampleSettings::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
ExampleSettings::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
ExampleSettings::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
ExampleSettings::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
ExampleSettings::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
ExampleSettings::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### clearError

Removes error message for user.

```php
ExampleSettings::clearError(  )
```







---

### setLabel

Label / title.

```php
ExampleSettings::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
ExampleSettings::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
ExampleSettings::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
ExampleSettings::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
ExampleSettings::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
ExampleSettings::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
ExampleSettings::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
ExampleSettings::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
ExampleSettings::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### getIndex



```php
ExampleSettings::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setName



```php
ExampleSettings::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
ExampleSettings::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
ExampleSettings::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
ExampleSettings::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
ExampleSettings::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getParentName



```php
ExampleSettings::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
ExampleSettings::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
ExampleSettings::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
ExampleSettings::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
ExampleSettings::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### setErrorMessage

Error message for the user.

```php
ExampleSettings::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
ExampleSettings::getName(  ): string
```







---

## ExampleTaxonomy





* Full name: \tutomvc\wp\taxonomy\ExampleTaxonomy
* Parent class: \tutomvc\wp\taxonomy\Taxonomy


### __construct



```php
ExampleTaxonomy::__construct(  )
```







---

### wp_register



```php
ExampleTaxonomy::wp_register(  )
```







---

### wp_render



```php
ExampleTaxonomy::wp_render(  $post,  $taxonomy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$post` | **** |  |
| `$taxonomy` | **** |  |




---

### wp_filter_manage_columns



```php
ExampleTaxonomy::wp_filter_manage_columns(  $columns )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columns` | **** |  |




---

### wp_action_manage_custom_column



```php
ExampleTaxonomy::wp_action_manage_custom_column(  $out,  $columnName,  $termID )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$out` | **** |  |
| `$columnName` | **** |  |
| `$termID` | **** |  |




---

### addColumn



```php
ExampleTaxonomy::addColumn( \tutomvc\wp\taxonomy\WPAdminTaxonomyColumn $column )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **\tutomvc\wp\taxonomy\WPAdminTaxonomyColumn** |  |




---

### getColumn



```php
ExampleTaxonomy::getColumn(  $columnName ): null|\tutomvc\wp\core\model\vo\WPAdminColumn
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columnName` | **** |  |




---

### getObjectTypes



```php
ExampleTaxonomy::getObjectTypes(  ): array
```







---

### setObjectTypes



```php
ExampleTaxonomy::setObjectTypes( array $objectTypes )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$objectTypes` | **array** |  |




---

### getArgs



```php
ExampleTaxonomy::getArgs(  ): array
```







---

### setArgs



```php
ExampleTaxonomy::setArgs( array $args ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$args` | **array** |  |



**See Also:**

* https://codex.wordpress.org/Function_Reference/register_taxonomy 

---

### setArg



```php
ExampleTaxonomy::setArg( string $arg, mixed $value ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$arg` | **string** |  |
| `$value` | **mixed** |  |




---

### getArg



```php
ExampleTaxonomy::getArg(  $arg ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$arg` | **** |  |




---

### getName



```php
ExampleTaxonomy::getName(  ): string
```







---

### setName



```php
ExampleTaxonomy::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

## ExceptionModule





* Full name: \tutomvc\wp\exception\ExceptionModule


### activate



```php
ExceptionModule::activate(  ): \tutomvc\wp\exception\ExceptionModuleFacade
```



* This method is **static**.



---

### getInstance



```php
ExceptionModule::getInstance(  ): \tutomvc\wp\exception\ExceptionModuleFacade
```



* This method is **static**.



---

## ExceptionModuleFacade

Class Facade



* Full name: \tutomvc\wp\exception\ExceptionModuleFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
ExceptionModuleFacade::__construct(  )
```







---

### prepController

Override.

```php
ExceptionModuleFacade::prepController(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
ExceptionModuleFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
ExceptionModuleFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
ExceptionModuleFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
ExceptionModuleFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
ExceptionModuleFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
ExceptionModuleFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
ExceptionModuleFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
ExceptionModuleFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
ExceptionModuleFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
ExceptionModuleFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
ExceptionModuleFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
ExceptionModuleFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
ExceptionModuleFacade::getKey(  )
```







---

### setURL



```php
ExceptionModuleFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
ExceptionModuleFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
ExceptionModuleFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
ExceptionModuleFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
ExceptionModuleFacade::onRegister(  )
```







---

### getCacheDriver



```php
ExceptionModuleFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
ExceptionModuleFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

### executeShutdown



```php
ExceptionModuleFacade::executeShutdown(  )
```







---

### executeException



```php
ExceptionModuleFacade::executeException( \Herrera\Json\Exception\Exception|\Throwable $exception )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$exception` | **\Herrera\Json\Exception\Exception&#124;\Throwable** |  |




---

### executeError



```php
ExceptionModuleFacade::executeError(  $errorLevel,  $errorMessage,  $errorFile,  $errorLine,  $errorContext = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorLevel` | **** |  |
| `$errorMessage` | **** |  |
| `$errorFile` | **** |  |
| `$errorLine` | **** |  |
| `$errorContext` | **** |  |




---

### renderException



```php
ExceptionModuleFacade::renderException( \Herrera\Json\Exception\Exception|\Throwable $exception )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$exception` | **\Herrera\Json\Exception\Exception&#124;\Throwable** |  |




---

## Facade

Class Facade



* Full name: \tutomvc\wp\core\facade\Facade


### __construct



```php
Facade::__construct(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
Facade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
Facade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
Facade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
Facade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
Facade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
Facade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
Facade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
Facade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
Facade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
Facade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
Facade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
Facade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
Facade::getKey(  )
```







---

### setURL



```php
Facade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
Facade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
Facade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
Facade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
Facade::onRegister(  )
```







---

### getCacheDriver



```php
Facade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
Facade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

## FileUtil





* Full name: \tutomvc\core\utils\FileUtil


### listFiles



```php
FileUtil::listFiles(  $directory ): array
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$directory` | **** |  |




---

### removeDirectoryRecursively



```php
FileUtil::removeDirectoryRecursively(  $directory ): boolean
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$directory` | **** |  |




---

### sanitizePath

Removes double slashes.

```php
FileUtil::sanitizePath(  $path ): mixed|string
```

Trims last slash.

* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$path` | **** |  |




---

## FilterCommand





* Full name: \tutomvc\wp\core\controller\command\FilterCommand
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
FilterCommand::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
FilterCommand::register(  )
```







---

### remove



```php
FilterCommand::remove(  )
```







---

### execute

Override.

```php
FilterCommand::execute(  )
```







---

### setName



```php
FilterCommand::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
FilterCommand::getName(  )
```







---

### setExecutionLimit



```php
FilterCommand::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
FilterCommand::getExecutionLimit(  )
```







---

### getExecutionCount



```php
FilterCommand::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
FilterCommand::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
FilterCommand::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
FilterCommand::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
FilterCommand::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
FilterCommand::onRegister(  )
```







---

### getFacadeKey



```php
FilterCommand::getFacadeKey(  ): mixed
```







---

## FissileFormGroup

FissileFormGroup is a FormGroup that can clone itself - like a fission - but without factoring more instances of the same class.

FissileFormGroup just clones the value map.

* Full name: \tutomvc\core\form\groups\FissileFormGroup
* Parent class: \tutomvc\core\form\groups\FormGroup


### __construct



```php
FissileFormGroup::__construct( string $name, null $title = NULL, null $description = NULL, integer $minimumFissions = 1, integer $maximumFissions = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **null** |  |
| `$description` | **null** |  |
| `$minimumFissions` | **integer** | Minimum clones. A int lower than one equals to unlimited. |
| `$maximumFissions` | **integer** | Maximum clones. A int lower than one equals to unlimited. |




---

### addFormElement



```php
FissileFormGroup::addFormElement( \tutomvc\core\form\FormElement $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
FissileFormGroup::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
FissileFormGroup::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
FissileFormGroup::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### formatRootElementName



```php
FissileFormGroup::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
FissileFormGroup::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
FissileFormGroup::formatFooterOutput(  ): string
```







---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
FissileFormGroup::formatFormElementOutput(  ): string
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
FissileFormGroup::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### reset

Resets value and clear errors.

```php
FissileFormGroup::reset(  )
```







---

### clearErrors

Remove errors.

```php
FissileFormGroup::clearErrors(  )
```







---

### getErrors

Returns array of errors if errors exists.

```php
FissileFormGroup::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFlatErrors

Returns flat array of errors.

```php
FissileFormGroup::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
FissileFormGroup::getFormElements(  ): array
```







---

### setFormElements



```php
FissileFormGroup::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
FissileFormGroup::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
FissileFormGroup::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
FissileFormGroup::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
FissileFormGroup::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### setValue

The value.

```php
FissileFormGroup::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
FissileFormGroup::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
FissileFormGroup::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
FissileFormGroup::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getNameAsParent



```php
FissileFormGroup::getNameAsParent(  ): string
```







---

### setParentName

If this form element is nested, it will have a parent name.

```php
FissileFormGroup::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### setIndex

Will be used if this single is set to false.

```php
FissileFormGroup::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
FissileFormGroup::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
FissileFormGroup::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
FissileFormGroup::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
FissileFormGroup::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
FissileFormGroup::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
FissileFormGroup::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
FissileFormGroup::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
FissileFormGroup::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Expects fission data array.

```php
FissileFormGroup::parse( array $dataArray ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |




---

### clearError

Removes error message for user.

```php
FissileFormGroup::clearError(  )
```







---

### setLabel

Label / title.

```php
FissileFormGroup::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
FissileFormGroup::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
FissileFormGroup::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
FissileFormGroup::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
FissileFormGroup::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
FissileFormGroup::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
FissileFormGroup::output(  )
```







---

### formatOutput



```php
FissileFormGroup::formatOutput(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
FissileFormGroup::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
FissileFormGroup::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Do not use. Use setMin() and setMax() instead.

```php
FissileFormGroup::setSingle( boolean $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **boolean** |  |



**See Also:**

* \tutomvc\core\form\groups\FissileFormGroup::setMaximumFissions() - setMin()

---

### getIndex



```php
FissileFormGroup::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setName



```php
FissileFormGroup::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
FissileFormGroup::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
FissileFormGroup::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
FissileFormGroup::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
FissileFormGroup::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getParentName



```php
FissileFormGroup::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
FissileFormGroup::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
FissileFormGroup::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
FissileFormGroup::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
FissileFormGroup::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### setErrorMessage

Error message for the user.

```php
FissileFormGroup::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
FissileFormGroup::getName(  ): string
```







---

### resetFissions



```php
FissileFormGroup::resetFissions(  )
```







---

### count



```php
FissileFormGroup::count(  )
```







---

### switchToFission



```php
FissileFormGroup::switchToFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### hasReachedMax



```php
FissileFormGroup::hasReachedMax(  )
```







---

### getMaximumFissions



```php
FissileFormGroup::getMaximumFissions(  ): integer
```







---

### setMaximumFissions

Max amount of duplications.

```php
FissileFormGroup::setMaximumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### getMinimumFissions



```php
FissileFormGroup::getMinimumFissions(  ): integer
```







---

### setMinimumFissions

Minimum amount of duplications.

```php
FissileFormGroup::setMinimumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### setCurrentValueToFission

Set current value to fissions at the specified index.

```php
FissileFormGroup::setCurrentValueToFission( null|integer $atIndex = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$atIndex` | **null&#124;integer** | Current index if NULL |




---

### setValueByFission



```php
FissileFormGroup::setValueByFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### setFissionsValue



```php
FissileFormGroup::setFissionsValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getFissionsValue



```php
FissileFormGroup::getFissionsValue(  $call_user_func = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **** |  |




---

### getFissionsValueFlatten



```php
FissileFormGroup::getFissionsValueFlatten( callable|null $call_user_func = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getFissionValueAt



```php
FissileFormGroup::getFissionValueAt(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

## FormElement

Base class of all classes in this package.



* Full name: \tutomvc\core\form\FormElement
* Parent class: \tutomvc\core\model\NameObject


### __construct



```php
FormElement::__construct( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |




---

### getName

A single name-identifier. Whatever string you like sets through the constructor.<br/>
**NOT** the same as elementName.

```php
FormElement::getName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - __construct}

---

### setName

Should only be set from constructor and never be changed after that.

```php
FormElement::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
FormElement::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
FormElement::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
FormElement::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
FormElement::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
FormElement::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
FormElement::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
FormElement::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
FormElement::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
FormElement::reset(  )
```







---

### clearError

Removes error message for user.

```php
FormElement::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
FormElement::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
FormElement::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
FormElement::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
FormElement::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
FormElement::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
FormElement::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
FormElement::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
FormElement::output(  )
```







---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
FormElement::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
FormElement::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
FormElement::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### formatErrorMessageOutput

Generates div containing error message.

```php
FormElement::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
FormElement::formatFormElementOutput(  ): string
```







---

### isSingle



```php
FormElement::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
FormElement::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
FormElement::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
FormElement::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
FormElement::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### setValue

The value.

```php
FormElement::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
FormElement::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getDefaultValue



```php
FormElement::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
FormElement::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
FormElement::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
FormElement::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
FormElement::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
FormElement::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
FormElement::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
FormElement::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
FormElement::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
FormElement::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
FormElement::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

## FormGroup

A group of form elements. Can be other FormGroups or FormInputs.



* Full name: \tutomvc\core\form\groups\FormGroup
* Parent class: \tutomvc\core\form\FormElement

**See Also:**

* \tutomvc\core\form\inputs\FormInput - FormInput

### __construct



```php
FormGroup::__construct( string $name,  $title = NULL,  $description = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **** |  |
| `$description` | **** |  |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
FormGroup::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
FormGroup::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
FormGroup::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
FormGroup::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
FormGroup::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
FormGroup::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
FormGroup::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
FormGroup::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
FormGroup::reset(  )
```







---

### clearError

Removes error message for user.

```php
FormGroup::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
FormGroup::validate(  ): string|null
```







---

### setLabel

Label / title.

```php
FormGroup::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
FormGroup::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
FormGroup::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
FormGroup::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
FormGroup::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
FormGroup::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
FormGroup::output(  )
```







---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
FormGroup::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
FormGroup::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
FormGroup::formatFooterOutput(  ): string
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
FormGroup::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
FormGroup::formatFormElementOutput(  ): string
```







---

### isSingle



```php
FormGroup::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
FormGroup::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
FormGroup::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
FormGroup::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
FormGroup::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
FormGroup::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### setValue

The value.

```php
FormGroup::setValue( array|null $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **array&#124;null** |  |




---

### getValue

Generates a nested value-array.

```php
FormGroup::getValue( callable|null $call_user_func = NULL ): array|mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getDefaultValue



```php
FormGroup::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
FormGroup::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
FormGroup::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
FormGroup::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
FormGroup::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
FormGroup::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
FormGroup::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
FormGroup::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
FormGroup::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set in this element or any children, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
FormGroup::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\groups\{@link - setErrorMessage}* \tutomvc\core\form\groups\{@link - setValidationMethod}* \tutomvc\core\form\groups\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
FormGroup::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
FormGroup::getName(  ): string
```







---

### addFormElement



```php
FormGroup::addFormElement( \tutomvc\core\form\FormElement $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
FormGroup::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
FormGroup::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
FormGroup::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\{@link - getElementName}

---

### formatRootElementName



```php
FormGroup::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### clearErrors

Remove errors.

```php
FormGroup::clearErrors(  )
```







---

### getErrors

Returns nested array of errors.

```php
FormGroup::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFlatErrors

Returns flat array of errors.

```php
FormGroup::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
FormGroup::getFormElements(  ): array
```







---

### setFormElements



```php
FormGroup::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
FormGroup::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
FormGroup::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
FormGroup::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
FormGroup::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
FormGroup::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
FormGroup::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getNameAsParent



```php
FormGroup::getNameAsParent(  ): string
```







---

## FormInput

HTML element "input"



* Full name: \tutomvc\core\form\inputs\FormInput
* Parent class: \tutomvc\core\form\FormElement


### __construct



```php
FormInput::__construct( string $name,  $title,  $description = NULL,  $type = \tutomvc\core\form\inputs\FormInput::TYPE_TEXT,  $readonly = FALSE,  $placeholder = &quot;&quot;,  $single = TRUE )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **** |  |
| `$description` | **** |  |
| `$type` | **** |  |
| `$readonly` | **** |  |
| `$placeholder` | **** |  |
| `$single` | **** |  |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
FormInput::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
FormInput::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
FormInput::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
FormInput::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
FormInput::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
FormInput::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
FormInput::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
FormInput::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
FormInput::reset(  )
```







---

### clearError

Removes error message for user.

```php
FormInput::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
FormInput::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
FormInput::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
FormInput::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
FormInput::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
FormInput::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
FormInput::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
FormInput::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
FormInput::output(  )
```







---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
FormInput::formatOutput(  ): string
```







---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
FormInput::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
FormInput::formatFooterOutput(  ): string
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
FormInput::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
FormInput::formatFormElementOutput(  ): string
```







---

### isSingle



```php
FormInput::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
FormInput::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
FormInput::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
FormInput::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
FormInput::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
FormInput::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### setValue

The value.

```php
FormInput::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
FormInput::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getDefaultValue



```php
FormInput::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
FormInput::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
FormInput::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
FormInput::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
FormInput::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
FormInput::getElementName(  ): string
```







---

### getValidationMethod



```php
FormInput::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
FormInput::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
FormInput::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
FormInput::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
FormInput::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
FormInput::getName(  ): string
```







---

### getType



```php
FormInput::getType(  ): string
```







---

### setType

The type-attr of the element.

```php
FormInput::setType( string $type ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** |  |




---

### isReadOnly



```php
FormInput::isReadOnly(  ): boolean
```







---

### setReadOnly

Will add the readonly-attr.

```php
FormInput::setReadOnly( boolean $readOnly ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$readOnly` | **boolean** |  |




---

### getPlaceholder



```php
FormInput::getPlaceholder(  ): string
```







---

### setPlaceholder

Will add the placeholder-attr.

```php
FormInput::setPlaceholder( string $placeholder ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$placeholder` | **string** |  |




---

### getAccept



```php
FormInput::getAccept(  ): mixed
```







---

### setAccept

Specifies the types of files acceptable. Only if type is set to "file".

```php
FormInput::setAccept( string $accept ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$accept` | **string** | file_extension &#124; audio/* video/* image/* &#124; media_type |




---

### isAutocomplete



```php
FormInput::isAutocomplete(  ): boolean
```







---

### setAutocomplete

Will add the autocomplete-attr.

```php
FormInput::setAutocomplete( boolean $autocomplete ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autocomplete` | **boolean** |  |




---

### getSubmittedFile

Look for the element name in $_FILES IF this is a file-input-type.

```php
FormInput::getSubmittedFile(  ): null|array
```







---

### isAutofocus



```php
FormInput::isAutofocus(  ): boolean
```







---

### setAutofocus

Will add the autofocus-attr.

```php
FormInput::setAutofocus( boolean $autofocus ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autofocus` | **boolean** |  |




---

### getMin



```php
FormInput::getMin(  ): mixed
```







---

### setMin

Will add the min-attr for date- and number-type.

```php
FormInput::setMin( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $min ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMax



```php
FormInput::getMax(  ): mixed
```







---

### setMax

Will add the max-attr for date- and number-type.

```php
FormInput::setMax( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $max ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$max` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMaxlength



```php
FormInput::getMaxlength(  ): mixed
```







---

### setMaxlength

Will add the maxlength-attr.

```php
FormInput::setMaxlength( \tutomvc\core\form\inputs\number $maxlength ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$maxlength` | **\tutomvc\core\form\inputs\number** |  |




---

### isMultiple



```php
FormInput::isMultiple(  ): mixed
```







---

### setMultiple

Will add the multiple-attr and manipulate {@link setSingle}

```php
FormInput::setMultiple( boolean $multiple ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$multiple` | **boolean** |  |




---

### getPattern



```php
FormInput::getPattern(  ): mixed
```







---

### setPattern

Will add the pattern-attr.

```php
FormInput::setPattern( \tutomvc\core\form\inputs\regexp $pattern ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pattern` | **\tutomvc\core\form\inputs\regexp** |  |




---

### isRequired



```php
FormInput::isRequired(  ): boolean
```







---

### setRequired

Will add the required-attr.

```php
FormInput::setRequired( boolean $required ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$required` | **boolean** |  |




---

### getAlt



```php
FormInput::getAlt(  ): mixed
```







---

### setAlt

Specifies an alternate text for images (only for type="image")

```php
FormInput::setAlt( string $alt ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$alt` | **string** |  |




---

### isChecked

For checkboxes.

```php
FormInput::isChecked(  ): boolean
```







---

### isDisabled



```php
FormInput::isDisabled(  ): boolean
```







---

### setDisabled

Will add the disabled-attr.

```php
FormInput::setDisabled( boolean $disabled ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$disabled` | **boolean** |  |




---

### getSize



```php
FormInput::getSize(  ): \tutomvc\core\form\inputs\number
```







---

### setSize

Specifies the width, in characters.

```php
FormInput::setSize( \tutomvc\core\form\inputs\number $size ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **\tutomvc\core\form\inputs\number** |  |




---

### getSrc



```php
FormInput::getSrc(  ): string|null
```







---

### setSrc

Specifies the URL of the image to use as a submit button (only for type="image")
Will add the src-attr.

```php
FormInput::setSrc( string $src ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** |  |




---

### getStep



```php
FormInput::getStep(  ): mixed
```







---

### setStep

Specifies the legal number intervals for an input field.

```php
FormInput::setStep( mixed $step ): $this
```

Will add the step-attr.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$step` | **mixed** |  |




---

### getWidth



```php
FormInput::getWidth(  ): mixed
```







---

### setWidth

Specifies the width of an input-element (only for type="image")
Will add the width-attr.

```php
FormInput::setWidth( mixed $width ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **mixed** | Pixels |




---

### getHeight



```php
FormInput::getHeight(  ): mixed
```







---

### setHeight

Specifies the height of an input-element (only for type="image")
Will add the height-attr.

```php
FormInput::setHeight( mixed $height ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **mixed** | Pixels |




---

## FormInputAddon

Addon for {@link tutomvc\core\form\groups\FormInputGroup}.<br/>
Doesn't have any value, just a visual addon.



* Full name: \tutomvc\core\form\inputs\FormInputAddon
* Parent class: \tutomvc\core\form\FormElement

**See Also:**

* http://getbootstrap.com/components/#input-groups-buttons 

### __construct



```php
FormInputAddon::__construct(  $label )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label` | **** |  |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
FormInputAddon::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
FormInputAddon::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
FormInputAddon::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
FormInputAddon::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
FormInputAddon::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
FormInputAddon::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
FormInputAddon::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
FormInputAddon::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
FormInputAddon::reset(  )
```







---

### clearError

Removes error message for user.

```php
FormInputAddon::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
FormInputAddon::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
FormInputAddon::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
FormInputAddon::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
FormInputAddon::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
FormInputAddon::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
FormInputAddon::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
FormInputAddon::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
FormInputAddon::output(  )
```







---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
FormInputAddon::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
FormInputAddon::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
FormInputAddon::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### formatErrorMessageOutput

Generates div containing error message.

```php
FormInputAddon::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
FormInputAddon::formatFormElementOutput(  ): string
```







---

### isSingle



```php
FormInputAddon::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
FormInputAddon::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
FormInputAddon::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
FormInputAddon::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
FormInputAddon::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
FormInputAddon::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### setValue

The value.

```php
FormInputAddon::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
FormInputAddon::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getDefaultValue



```php
FormInputAddon::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
FormInputAddon::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
FormInputAddon::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
FormInputAddon::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
FormInputAddon::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
FormInputAddon::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
FormInputAddon::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
FormInputAddon::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
FormInputAddon::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
FormInputAddon::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
FormInputAddon::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName

A single name-identifier. Whatever string you like sets through the constructor.<br/>
**NOT** the same as elementName.

```php
FormInputAddon::getName(  ): string
```







---

## FormInputGroup

A group of inputs.



* Full name: \tutomvc\core\form\groups\FormInputGroup
* Parent class: \tutomvc\core\form\groups\FormGroup

**See Also:**

* http://getbootstrap.com/components/#input-groups 

### __construct



```php
FormInputGroup::__construct(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### addFormElement



```php
FormInputGroup::addFormElement( \tutomvc\core\form\FormElement|\tutomvc\core\form\inputs\FormInputAddon $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement&#124;\tutomvc\core\form\inputs\FormInputAddon** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
FormInputGroup::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
FormInputGroup::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
FormInputGroup::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\{@link - getElementName}

---

### formatRootElementName



```php
FormInputGroup::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
FormInputGroup::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
FormInputGroup::formatFooterOutput(  ): string
```







---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
FormInputGroup::formatFormElementOutput(  ): string
```





**Return Value:**

The <input/> element



---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
FormInputGroup::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### reset

Resets value and clear errors.

```php
FormInputGroup::reset(  )
```







---

### clearErrors

Remove errors.

```php
FormInputGroup::clearErrors(  )
```







---

### getErrors

Returns nested array of errors.

```php
FormInputGroup::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFlatErrors

Returns flat array of errors.

```php
FormInputGroup::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
FormInputGroup::getFormElements(  ): array
```







---

### setFormElements



```php
FormInputGroup::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
FormInputGroup::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
FormInputGroup::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
FormInputGroup::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
FormInputGroup::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### setValue

The value.

```php
FormInputGroup::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
FormInputGroup::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
FormInputGroup::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
FormInputGroup::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getNameAsParent



```php
FormInputGroup::getNameAsParent(  ): string
```







---

### setParentName

If this form element is nested, it will have a parent name.

```php
FormInputGroup::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### setIndex

Indexes not supported

```php
FormInputGroup::setIndex( integer|null $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **integer&#124;null** |  |




---

### hasError

If a error message is set in this element or any children, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
FormInputGroup::hasError(  ): boolean
```







---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
FormInputGroup::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
FormInputGroup::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
FormInputGroup::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
FormInputGroup::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
FormInputGroup::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
FormInputGroup::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
FormInputGroup::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
FormInputGroup::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### clearError

Removes error message for user.

```php
FormInputGroup::clearError(  )
```







---

### setLabel

Label / title.

```php
FormInputGroup::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
FormInputGroup::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
FormInputGroup::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
FormInputGroup::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
FormInputGroup::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
FormInputGroup::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
FormInputGroup::output(  )
```







---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
FormInputGroup::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatErrorMessageOutput



```php
FormInputGroup::formatErrorMessageOutput(  )
```







---

### isSingle



```php
FormInputGroup::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
FormInputGroup::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
FormInputGroup::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setName



```php
FormInputGroup::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
FormInputGroup::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
FormInputGroup::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
FormInputGroup::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
FormInputGroup::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getParentName



```php
FormInputGroup::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
FormInputGroup::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
FormInputGroup::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
FormInputGroup::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
FormInputGroup::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### setErrorMessage

Error message for the user.

```php
FormInputGroup::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
FormInputGroup::getName(  ): string
```







---

## GetPostMetadataFilter





* Full name: \tutomvc\wp\metabox\GetPostMetadataFilter
* Parent class: \tutomvc\wp\core\controller\command\FilterCommand


### register

Override.

```php
GetPostMetadataFilter::register(  )
```







---

### remove



```php
GetPostMetadataFilter::remove(  )
```







---

### __construct



```php
GetPostMetadataFilter::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### execute



```php
GetPostMetadataFilter::execute(  )
```







---

### setName



```php
GetPostMetadataFilter::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
GetPostMetadataFilter::getName(  )
```







---

### setExecutionLimit



```php
GetPostMetadataFilter::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
GetPostMetadataFilter::getExecutionLimit(  )
```







---

### getExecutionCount



```php
GetPostMetadataFilter::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
GetPostMetadataFilter::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
GetPostMetadataFilter::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
GetPostMetadataFilter::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
GetPostMetadataFilter::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
GetPostMetadataFilter::onRegister(  )
```







---

### getFacadeKey



```php
GetPostMetadataFilter::getFacadeKey(  ): mixed
```







---

## ImageSizeModule





* Full name: \tutomvc\wp\imagesize\ImageSizeModule


### add



```php
ImageSizeModule::add( \tutomvc\wp\imagesize\model\ImageSizeVO $imageSize ): \tutomvc\wp\imagesize\model\ImageSizeVO
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$imageSize` | **\tutomvc\wp\imagesize\model\ImageSizeVO** |  |




---

### getProxy



```php
ImageSizeModule::getProxy(  )
```



* This method is **static**.



---

### getFacade



```php
ImageSizeModule::getFacade(  ): \tutomvc\wp\imagesize\ImageSizeModuleFacade
```



* This method is **static**.



---

## ImageSizeModuleFacade

Class Facade



* Full name: \tutomvc\wp\imagesize\ImageSizeModuleFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
ImageSizeModuleFacade::__construct(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
ImageSizeModuleFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
ImageSizeModuleFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
ImageSizeModuleFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
ImageSizeModuleFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
ImageSizeModuleFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
ImageSizeModuleFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
ImageSizeModuleFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
ImageSizeModuleFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
ImageSizeModuleFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
ImageSizeModuleFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
ImageSizeModuleFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
ImageSizeModuleFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
ImageSizeModuleFacade::getKey(  )
```







---

### setURL



```php
ImageSizeModuleFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
ImageSizeModuleFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
ImageSizeModuleFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
ImageSizeModuleFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
ImageSizeModuleFacade::onRegister(  )
```







---

### getCacheDriver



```php
ImageSizeModuleFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
ImageSizeModuleFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

## ImageSizeNamesChooseFilter





* Full name: \tutomvc\wp\imagesize\controller\ImageSizeNamesChooseFilter
* Parent class: \tutomvc\wp\core\controller\command\FilterCommand


### register

Override.

```php
ImageSizeNamesChooseFilter::register(  )
```







---

### remove



```php
ImageSizeNamesChooseFilter::remove(  )
```







---

### __construct



```php
ImageSizeNamesChooseFilter::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### execute



```php
ImageSizeNamesChooseFilter::execute(  )
```







---

### setName



```php
ImageSizeNamesChooseFilter::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
ImageSizeNamesChooseFilter::getName(  )
```







---

### setExecutionLimit



```php
ImageSizeNamesChooseFilter::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
ImageSizeNamesChooseFilter::getExecutionLimit(  )
```







---

### getExecutionCount



```php
ImageSizeNamesChooseFilter::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
ImageSizeNamesChooseFilter::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
ImageSizeNamesChooseFilter::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
ImageSizeNamesChooseFilter::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
ImageSizeNamesChooseFilter::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
ImageSizeNamesChooseFilter::onRegister(  )
```







---

### getFacadeKey



```php
ImageSizeNamesChooseFilter::getFacadeKey(  ): mixed
```







---

## ImageSizeProxy





* Full name: \tutomvc\wp\imagesize\model\ImageSizeProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
ImageSizeProxy::__construct(  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### onRegister

Called by the framework when registered and in the facade scope.

```php
ImageSizeProxy::onRegister(  )
```







---

### add



```php
ImageSizeProxy::add( \tutomvc\wp\imagesize\model\ImageSizeVO $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **\tutomvc\wp\imagesize\model\ImageSizeVO** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### delete



```php
ImageSizeProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
ImageSizeProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
ImageSizeProxy::count(  )
```







---

### get



```php
ImageSizeProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
ImageSizeProxy::getMap(  )
```







---

### getName



```php
ImageSizeProxy::getName(  )
```







---

### initializeFacadeKey



```php
ImageSizeProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
ImageSizeProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
ImageSizeProxy::getFacadeKey(  ): mixed
```







---

## ImageSizeVO





* Full name: \tutomvc\wp\imagesize\model\ImageSizeVO
* Parent class: \tutomvc\core\model\NameObject


### __construct



```php
ImageSizeVO::__construct(  $name,  $title,  $width,  $height,  $crop = FALSE )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |
| `$title` | **** |  |
| `$width` | **** |  |
| `$height` | **** |  |
| `$crop` | **** |  |




---

### getName



```php
ImageSizeVO::getName(  ): string
```







---

### setName



```php
ImageSizeVO::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### setTitle



```php
ImageSizeVO::setTitle(  $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **** |  |




---

### getTitle



```php
ImageSizeVO::getTitle(  )
```







---

### setWidth



```php
ImageSizeVO::setWidth(  $width )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **** |  |




---

### getWidth



```php
ImageSizeVO::getWidth(  )
```







---

### setHeight



```php
ImageSizeVO::setHeight(  $height )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **** |  |




---

### getHeight



```php
ImageSizeVO::getHeight(  )
```







---

### setCrop



```php
ImageSizeVO::setCrop(  $crop )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$crop` | **** |  |




---

### getCrop



```php
ImageSizeVO::getCrop(  )
```







---

## LinkUtil

LinkUtility



* Full name: \tutomvc\wp\system\utils\LinkUtil


### isVideoLink



```php
LinkUtil::isVideoLink(  $url )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **** |  |




---

### getYouTubeID



```php
LinkUtil::getYouTubeID(  $url )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **** |  |




---

### isVimeo



```php
LinkUtil::isVimeo(  $url )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **** |  |




---

### getVimeoID



```php
LinkUtil::getVimeoID(  $url )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **** |  |




---

## LocalStorageCacheDriver





* Full name: \tutomvc\wp\core\model\cache\LocalStorageCacheDriver
* This class implements: \tutomvc\wp\core\model\cache\ICacheDriver


### formatPath



```php
LocalStorageCacheDriver::formatPath(  $group, string $key = NULL ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$group` | **** |  |
| `$key` | **string** |  |




---

### formatCache



```php
LocalStorageCacheDriver::formatCache(  $key,  $data,  $expire )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |
| `$data` | **** |  |
| `$expire` | **** |  |




---

### readCacheFromFile



```php
LocalStorageCacheDriver::readCacheFromFile(  $filePath )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$filePath` | **** |  |




---

### set



```php
LocalStorageCacheDriver::set( string|integer $key, mixed $data, string $group = &#039;&#039;, integer $expire ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string&#124;integer** |  |
| `$data` | **mixed** |  |
| `$group` | **string** |  |
| `$expire` | **integer** |  |




---

### get



```php
LocalStorageCacheDriver::get( string|integer $key, string $group = &#039;&#039; ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string&#124;integer** |  |
| `$group` | **string** |  |




---

### getGroup



```php
LocalStorageCacheDriver::getGroup( string $group = &#039;&#039; ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$group` | **string** |  |




---

### delete



```php
LocalStorageCacheDriver::delete( string|integer $key, string $group = &#039;&#039; ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string&#124;integer** |  |
| `$group` | **string** |  |




---

### deleteGroup



```php
LocalStorageCacheDriver::deleteGroup( string $group = &#039;&#039; ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$group` | **string** |  |




---

### setFacadeKey



```php
LocalStorageCacheDriver::setFacadeKey( string $facadeKey )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facadeKey` | **string** |  |




---

### getFacadeKey



```php
LocalStorageCacheDriver::getFacadeKey(  ): string
```







---

### getFacade



```php
LocalStorageCacheDriver::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

## LogModule





* Full name: \tutomvc\wp\log\LogModule


### add



```php
LogModule::add(  $message )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **** |  |




---

### print_r



```php
LogModule::print_r(  $expression )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$expression` | **** |  |




---

### clear



```php
LogModule::clear(  $time )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$time` | **** |  |




---

### getInstance



```php
LogModule::getInstance(  ): \tutomvc\wp\log\LogModuleFacade
```



* This method is **static**.



---

### getProxy



```php
LogModule::getProxy(  ): \tutomvc\wp\log\LogProxy
```



* This method is **static**.



---

## LogModuleFacade

Class Facade



* Full name: \tutomvc\wp\log\LogModuleFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
LogModuleFacade::__construct(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
LogModuleFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
LogModuleFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
LogModuleFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
LogModuleFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
LogModuleFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
LogModuleFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
LogModuleFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
LogModuleFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
LogModuleFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
LogModuleFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
LogModuleFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
LogModuleFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
LogModuleFacade::getKey(  )
```







---

### setURL



```php
LogModuleFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
LogModuleFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
LogModuleFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
LogModuleFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
LogModuleFacade::onRegister(  )
```







---

### getCacheDriver



```php
LogModuleFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
LogModuleFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

## LogProxy





* Full name: \tutomvc\wp\log\LogProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
LogProxy::__construct(  )
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
LogProxy::onRegister(  )
```







---

### add



```php
LogProxy::add( \tutomvc\core\model\ValueObject $item, null $key = NULL, boolean|FALSE $override = FALSE ): integer
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **\tutomvc\core\model\ValueObject** |  |
| `$key` | **null** |  |
| `$override` | **boolean&#124;FALSE** |  |




---

### delete



```php
LogProxy::delete(  $time ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$time` | **** |  |




---

### has



```php
LogProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
LogProxy::count(  )
```







---

### get



```php
LogProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
LogProxy::getMap(  )
```







---

### getName



```php
LogProxy::getName(  )
```







---

### initializeFacadeKey



```php
LogProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
LogProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
LogProxy::getFacadeKey(  ): mixed
```







---

### getLogFileByTimestamp



```php
LogProxy::getLogFileByTimestamp(  $time )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$time` | **** |  |




---

### getLogFilePath



```php
LogProxy::getLogFilePath(  $year,  $month,  $day )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$year` | **** |  |
| `$month` | **** |  |
| `$day` | **** |  |




---

### getLogPath



```php
LogProxy::getLogPath(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

## MetaBox

FissileFormGroup is a FormGroup that can clone itself - like a fission - but without factoring more instances of the same class.

FissileFormGroup just clones the value map.

* Full name: \tutomvc\wp\metabox\MetaBox
* Parent class: \tutomvc\core\form\groups\FissileFormGroup


### __construct



```php
MetaBox::__construct( string $name, string $title, string $description, string|array $postTypes, integer $min, integer $max = -1, string $context = \tutomvc\wp\metabox\MetaBox::CONTEXT_NORMAL, string $priority = \tutomvc\wp\metabox\MetaBox::PRIORITY_DEFAULT )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **string** |  |
| `$description` | **string** |  |
| `$postTypes` | **string&#124;array** |  |
| `$min` | **integer** |  |
| `$max` | **integer** |  |
| `$context` | **string** |  |
| `$priority` | **string** |  |



**See Also:**

* https://codex.wordpress.org/Function_Reference/add_meta_box 

---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
MetaBox::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### resetFissions



```php
MetaBox::resetFissions(  )
```







---

### count



```php
MetaBox::count(  )
```







---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
MetaBox::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\{@link - getElementName}

---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
MetaBox::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### switchToFission



```php
MetaBox::switchToFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
MetaBox::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
MetaBox::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
MetaBox::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
MetaBox::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### hasReachedMax



```php
MetaBox::hasReachedMax(  )
```







---

### setSingle

Whether this form element just contains a single input of data.

```php
MetaBox::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getMaximumFissions



```php
MetaBox::getMaximumFissions(  ): integer
```







---

### setMaximumFissions

Max amount of duplications.

```php
MetaBox::setMaximumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### getMinimumFissions



```php
MetaBox::getMinimumFissions(  ): integer
```







---

### setMinimumFissions

Minimum amount of duplications.

```php
MetaBox::setMinimumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### setCurrentValueToFission

Set current value to fissions at the specified index.

```php
MetaBox::setCurrentValueToFission( null|integer $atIndex = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$atIndex` | **null&#124;integer** | Current index if NULL |




---

### setValueByFission



```php
MetaBox::setValueByFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### setFissionsValue



```php
MetaBox::setFissionsValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getFissionsValue



```php
MetaBox::getFissionsValue(  $call_user_func = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
MetaBox::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getFissionsValueFlatten



```php
MetaBox::getFissionsValueFlatten( callable|null $call_user_func = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getFissionValueAt



```php
MetaBox::getFissionValueAt(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### getErrors

Returns nested array of errors.

```php
MetaBox::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### addFormElement



```php
MetaBox::addFormElement( \tutomvc\core\form\FormElement $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
MetaBox::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
MetaBox::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### formatRootElementName



```php
MetaBox::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
MetaBox::formatFormElementOutput(  ): string
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
MetaBox::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### reset

Resets value and clear errors.

```php
MetaBox::reset(  )
```







---

### clearErrors

Remove errors.

```php
MetaBox::clearErrors(  )
```







---

### getFlatErrors

Returns flat array of errors.

```php
MetaBox::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
MetaBox::getFormElements(  ): array
```







---

### setFormElements



```php
MetaBox::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
MetaBox::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
MetaBox::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### setValue

The value.

```php
MetaBox::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
MetaBox::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
MetaBox::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getNameAsParent



```php
MetaBox::getNameAsParent(  ): string
```







---

### setParentName

If this form element is nested, it will have a parent name.

```php
MetaBox::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### setIndex

Will be used if this single is set to false.

```php
MetaBox::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
MetaBox::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
MetaBox::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
MetaBox::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
MetaBox::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
MetaBox::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
MetaBox::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
MetaBox::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
MetaBox::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### clearError

Removes error message for user.

```php
MetaBox::clearError(  )
```







---

### setLabel

Label / title.

```php
MetaBox::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
MetaBox::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
MetaBox::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
MetaBox::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
MetaBox::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
MetaBox::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
MetaBox::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
MetaBox::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
MetaBox::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### getIndex



```php
MetaBox::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setName



```php
MetaBox::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
MetaBox::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
MetaBox::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
MetaBox::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
MetaBox::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getParentName



```php
MetaBox::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
MetaBox::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
MetaBox::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
MetaBox::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
MetaBox::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### setErrorMessage

Error message for the user.

```php
MetaBox::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
MetaBox::getName(  ): string
```







---

### render



```php
MetaBox::render(  $post,  $metabox )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$post` | **** |  |
| `$metabox` | **** |  |




---

### filter



```php
MetaBox::filter(  $postID,  $metaKey,  $metaValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |
| `$metaKey` | **** |  |
| `$metaValue` | **** |  |




---

### countFissions



```php
MetaBox::countFissions(  $postID ): integer
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |




---

### update

Saves current fissions to the WordPress postmeta.

```php
MetaBox::update(  $postID ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |




---

### clear



```php
MetaBox::clear(  $postID )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |




---

### getPostTypes



```php
MetaBox::getPostTypes(  ): array
```







---

### getContext



```php
MetaBox::getContext(  ): mixed
```







---

### setContext



```php
MetaBox::setContext( mixed $context )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$context` | **mixed** |  |




---

### getPriority



```php
MetaBox::getPriority(  ): mixed
```







---

### setPriority



```php
MetaBox::setPriority( mixed $priority )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **mixed** |  |




---

## MetaBoxModule





* Full name: \tutomvc\wp\metabox\MetaBoxModule


### apply_filters



```php
MetaBoxModule::apply_filters(  $value, \tutomvc\core\form\FormElement $formElement, integer $postID ): mixed|void
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |
| `$formElement` | **\tutomvc\core\form\FormElement** |  |
| `$postID` | **integer** |  |




---

### constructFilterHookName



```php
MetaBoxModule::constructFilterHookName( \tutomvc\core\form\FormElement $formElement ): string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### add



```php
MetaBoxModule::add( \tutomvc\wp\metabox\MetaBox $metaBox )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$metaBox` | **\tutomvc\wp\metabox\MetaBox** |  |



**See Also:**

* https://codex.wordpress.org/Function_Reference/add_meta_box 

---

### get



```php
MetaBoxModule::get(  $metaBoxName ): \tutomvc\wp\metabox\MetaBox|null
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$metaBoxName` | **** |  |




---

### findMetaKey



```php
MetaBoxModule::findMetaKey(  $metaBoxName,  $formElementName,  $atIndex )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$metaBoxName` | **** |  |
| `$formElementName` | **** |  |
| `$atIndex` | **** |  |




---

### getWPPostMeta



```php
MetaBoxModule::getWPPostMeta( integer $postID, \tutomvc\wp\metabox\MetaBox $metaBox, \tutomvc\core\form\FormElement|null $formElement = NULL, integer|null $fissionIndex = NULL ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **integer** |  |
| `$metaBox` | **\tutomvc\wp\metabox\MetaBox** |  |
| `$formElement` | **\tutomvc\core\form\FormElement&#124;null** |  |
| `$fissionIndex` | **integer&#124;null** |  |




---

### getWPPostMetaByName



```php
MetaBoxModule::getWPPostMetaByName( integer $postID, string $metaBoxName, null|string $formElementName = NULL, null|integer $fissionIndex = NULL ): boolean|mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **integer** |  |
| `$metaBoxName` | **string** |  |
| `$formElementName` | **null&#124;string** |  |
| `$fissionIndex` | **null&#124;integer** |  |




---

### remove



```php
MetaBoxModule::remove(  $metaBoxName ): boolean
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$metaBoxName` | **** |  |




---

### getInstance



```php
MetaBoxModule::getInstance(  ): \tutomvc\wp\core\facade\Facade|\tutomvc\wp\metabox\MetaBoxModuleFacade
```



* This method is **static**.



---

### getProxy



```php
MetaBoxModule::getProxy(  ): null|\tutomvc\wp\metabox\MetaBoxProxy
```



* This method is **static**.



---

## MetaBoxModuleFacade

Class Facade



* Full name: \tutomvc\wp\metabox\MetaBoxModuleFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
MetaBoxModuleFacade::__construct(  )
```







---

### prepModel

Override.

```php
MetaBoxModuleFacade::prepModel(  )
```







---

### prepController

Override.

```php
MetaBoxModuleFacade::prepController(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
MetaBoxModuleFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
MetaBoxModuleFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
MetaBoxModuleFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
MetaBoxModuleFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
MetaBoxModuleFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
MetaBoxModuleFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
MetaBoxModuleFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
MetaBoxModuleFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
MetaBoxModuleFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
MetaBoxModuleFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
MetaBoxModuleFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
MetaBoxModuleFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
MetaBoxModuleFacade::getKey(  )
```







---

### setURL



```php
MetaBoxModuleFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
MetaBoxModuleFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
MetaBoxModuleFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
MetaBoxModuleFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
MetaBoxModuleFacade::onRegister(  )
```







---

### getCacheDriver



```php
MetaBoxModuleFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
MetaBoxModuleFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

## MetaBoxProxy





* Full name: \tutomvc\wp\metabox\MetaBoxProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
MetaBoxProxy::__construct(  )
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
MetaBoxProxy::onRegister(  )
```







---

### add



```php
MetaBoxProxy::add( mixed $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **mixed** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### delete



```php
MetaBoxProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
MetaBoxProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
MetaBoxProxy::count(  )
```







---

### get



```php
MetaBoxProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
MetaBoxProxy::getMap(  )
```







---

### getName



```php
MetaBoxProxy::getName(  )
```







---

### initializeFacadeKey



```php
MetaBoxProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
MetaBoxProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
MetaBoxProxy::getFacadeKey(  ): mixed
```







---

### getPostMetaByMetaKey



```php
MetaBoxProxy::getPostMetaByMetaKey( integer|string $postID, string $metaKey, boolean $suppressFilters = FALSE ): array|mixed|null|void
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **integer&#124;string** |  |
| `$metaKey` | **string** |  |
| `$suppressFilters` | **boolean** |  |




---

### mapPostMeta



```php
MetaBoxProxy::mapPostMeta( array $valueMap, integer|string $postID, \tutomvc\core\form\groups\FormGroup $formElement, boolean $suppressFilters ): null|array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$valueMap` | **array** |  |
| `$postID` | **integer&#124;string** |  |
| `$formElement` | **\tutomvc\core\form\groups\FormGroup** |  |
| `$suppressFilters` | **boolean** |  |




---

### getPostMetaFromDB

Straight up SQL query to avoid native WP methods that uses hooks.

```php
MetaBoxProxy::getPostMetaFromDB(  $postID,  $metaKey ): array|boolean|mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |
| `$metaKey` | **** |  |




---

### getPostMeta



```php
MetaBoxProxy::getPostMeta( integer $postID, \tutomvc\wp\metabox\MetaBox $metaBox, \tutomvc\core\form\FormElement|null $formElement = NULL, integer|null $fissionIndex = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **integer** |  |
| `$metaBox` | **\tutomvc\wp\metabox\MetaBox** |  |
| `$formElement` | **\tutomvc\core\form\FormElement&#124;null** |  |
| `$fissionIndex` | **integer&#124;null** |  |




---

### getPostMetaByName



```php
MetaBoxProxy::getPostMetaByName( integer $postID, string $metaBoxName, null|string $formElementName = NULL, null|integer $fissionIndex = NULL ): boolean|mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **integer** |  |
| `$metaBoxName` | **string** |  |
| `$formElementName` | **null&#124;string** |  |
| `$fissionIndex` | **null&#124;integer** |  |




---

## Model





* Full name: \tutomvc\wp\core\model\Model


### __construct



```php
Model::__construct(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getInstance



```php
Model::getInstance(  $key )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### registerProxy



```php
Model::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy ): \tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### getProxy



```php
Model::getProxy(  $name ): \tutomvc\wp\core\model\proxy\Proxy|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### hasProxy



```php
Model::hasProxy(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

## NameObject





* Full name: \tutomvc\core\model\NameObject


### __construct



```php
NameObject::__construct(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
NameObject::getName(  ): string
```







---

### setName



```php
NameObject::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

## NetworkAdminMenuAction





* Full name: \tutomvc\wp\adminmenu\controller\NetworkAdminMenuAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
NetworkAdminMenuAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
NetworkAdminMenuAction::register(  )
```







---

### remove



```php
NetworkAdminMenuAction::remove(  )
```







---

### execute



```php
NetworkAdminMenuAction::execute(  )
```







---

### setName



```php
NetworkAdminMenuAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
NetworkAdminMenuAction::getName(  )
```







---

### setExecutionLimit



```php
NetworkAdminMenuAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
NetworkAdminMenuAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
NetworkAdminMenuAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
NetworkAdminMenuAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
NetworkAdminMenuAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
NetworkAdminMenuAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
NetworkAdminMenuAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
NetworkAdminMenuAction::onRegister(  )
```







---

### getFacadeKey



```php
NetworkAdminMenuAction::getFacadeKey(  ): mixed
```







---

## NetworkAdminMenuPageProxy





* Full name: \tutomvc\wp\adminmenu\model\NetworkAdminMenuPageProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
NetworkAdminMenuPageProxy::__construct(  )
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
NetworkAdminMenuPageProxy::onRegister(  )
```







---

### add



```php
NetworkAdminMenuPageProxy::add( mixed $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **mixed** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### delete



```php
NetworkAdminMenuPageProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
NetworkAdminMenuPageProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
NetworkAdminMenuPageProxy::count(  )
```







---

### get



```php
NetworkAdminMenuPageProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
NetworkAdminMenuPageProxy::getMap(  )
```







---

### getName



```php
NetworkAdminMenuPageProxy::getName(  )
```







---

### initializeFacadeKey



```php
NetworkAdminMenuPageProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
NetworkAdminMenuPageProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
NetworkAdminMenuPageProxy::getFacadeKey(  ): mixed
```







---

## Notification





* Full name: \tutomvc\wp\notification\Notification
* Parent class: \tutomvc\core\model\ValueObject


### __construct



```php
Notification::__construct(  $content,  $type = \tutomvc\wp\notification\NotificationModule::TYPE_UPDATE )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **** |  |
| `$type` | **** |  |




---

### setValue



```php
Notification::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
Notification::getValue(  )
```







---

### getName



```php
Notification::getName(  ): string
```







---

### setName



```php
Notification::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

## NotificationModule





* Full name: \tutomvc\wp\notification\NotificationModule


### add



```php
NotificationModule::add(  $content,  $type = \tutomvc\wp\notification\NotificationModule::TYPE_UPDATE,  $addAsSessionCookie = FALSE )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$content` | **** |  |
| `$type` | **** |  |
| `$addAsSessionCookie` | **** |  |




---

### getInstance



```php
NotificationModule::getInstance(  ): \tutomvc\wp\notification\NotificationModuleFacade
```



* This method is **static**.



---

### getProxy



```php
NotificationModule::getProxy(  ): \tutomvc\wp\notification\NotificationProxy
```



* This method is **static**.



---

## NotificationModuleFacade

Class Facade



* Full name: \tutomvc\wp\notification\NotificationModuleFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
NotificationModuleFacade::__construct(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
NotificationModuleFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
NotificationModuleFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
NotificationModuleFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
NotificationModuleFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
NotificationModuleFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
NotificationModuleFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
NotificationModuleFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
NotificationModuleFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
NotificationModuleFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
NotificationModuleFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
NotificationModuleFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
NotificationModuleFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
NotificationModuleFacade::getKey(  )
```







---

### setURL



```php
NotificationModuleFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
NotificationModuleFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
NotificationModuleFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
NotificationModuleFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
NotificationModuleFacade::onRegister(  )
```







---

### getCacheDriver



```php
NotificationModuleFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
NotificationModuleFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

## NotificationProxy





* Full name: \tutomvc\wp\notification\NotificationProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
NotificationProxy::__construct(  )
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
NotificationProxy::onRegister(  )
```







---

### add



```php
NotificationProxy::add( mixed $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **mixed** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### delete



```php
NotificationProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
NotificationProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
NotificationProxy::count(  )
```







---

### get



```php
NotificationProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
NotificationProxy::getMap(  )
```







---

### getName



```php
NotificationProxy::getName(  )
```







---

### initializeFacadeKey



```php
NotificationProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
NotificationProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
NotificationProxy::getFacadeKey(  ): mixed
```







---

### addAsSessionCookie



```php
NotificationProxy::addAsSessionCookie( \tutomvc\wp\notification\Notification $notification ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$notification` | **\tutomvc\wp\notification\Notification** |  |




---

## PageCacheAdminMenuPage





* Full name: \tutomvc\wp\pagecache\model\adminmenu\PageCacheAdminMenuPage
* Parent class: \tutomvc\wp\adminmenu\model\AdminMenuPage


### __construct



```php
PageCacheAdminMenuPage::__construct(  $subpage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$subpage` | **** |  |




---

### render



```php
PageCacheAdminMenuPage::render(  )
```







---

### isSubmenuPage



```php
PageCacheAdminMenuPage::isSubmenuPage(  )
```







---

### getPageTitle



```php
PageCacheAdminMenuPage::getPageTitle(  ): string
```







---

### setPageTitle



```php
PageCacheAdminMenuPage::setPageTitle( string $pageTitle )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pageTitle` | **string** |  |




---

### getMenuTitle



```php
PageCacheAdminMenuPage::getMenuTitle(  ): string
```







---

### setMenuTitle



```php
PageCacheAdminMenuPage::setMenuTitle( string $menuTitle )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$menuTitle` | **string** |  |




---

### getCapability



```php
PageCacheAdminMenuPage::getCapability(  ): string
```







---

### setCapability



```php
PageCacheAdminMenuPage::setCapability( string $capability )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$capability` | **string** |  |




---

### getMenuSlug



```php
PageCacheAdminMenuPage::getMenuSlug(  ): string
```







---

### setMenuSlug



```php
PageCacheAdminMenuPage::setMenuSlug( string $menuSlug )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$menuSlug` | **string** |  |




---

### getIconURL



```php
PageCacheAdminMenuPage::getIconURL(  ): string
```







---

### setIconURL

Only for root menu pages without parents.

```php
PageCacheAdminMenuPage::setIconURL( string $iconURL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$iconURL` | **string** |  |




---

### getPosition



```php
PageCacheAdminMenuPage::getPosition(  ): string
```







---

### setPosition

* Only for root menu pages without parents.

```php
PageCacheAdminMenuPage::setPosition( string $position )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$position` | **string** |  |




---

### getParentSlug



```php
PageCacheAdminMenuPage::getParentSlug(  ): string
```







---

### setParentSlug



```php
PageCacheAdminMenuPage::setParentSlug( string $parentSlug )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentSlug` | **string** |  |




---

## PageCacheFacade

Class Facade



* Full name: \tutomvc\wp\pagecache\PageCacheFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
PageCacheFacade::__construct(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
PageCacheFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
PageCacheFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
PageCacheFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
PageCacheFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
PageCacheFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
PageCacheFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
PageCacheFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
PageCacheFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
PageCacheFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
PageCacheFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
PageCacheFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
PageCacheFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
PageCacheFacade::getKey(  )
```







---

### setURL



```php
PageCacheFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
PageCacheFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
PageCacheFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
PageCacheFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
PageCacheFacade::onRegister(  )
```







---

### getCacheDriver



```php
PageCacheFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
PageCacheFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

### getPageCacheProxy



```php
PageCacheFacade::getPageCacheProxy(  ): \tutomvc\wp\pagecache\model\proxy\PageCacheProxy
```







---

## PageCacheModule





* Full name: \tutomvc\wp\pagecache\PageCacheModule


### activate



```php
PageCacheModule::activate(  ): \tutomvc\wp\pagecache\PageCacheFacade
```



* This method is **static**.



---

### initialize



```php
PageCacheModule::initialize(  )
```



* This method is **static**.



---

### hasLoggedInCookies



```php
PageCacheModule::hasLoggedInCookies(  )
```



* This method is **static**.



---

### formatCachePagePathByURL



```php
PageCacheModule::formatCachePagePathByURL(  $url )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **** |  |




---

### formatPageCacheRoot



```php
PageCacheModule::formatPageCacheRoot( null $relativePath = NULL ): mixed|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **null** |  |




---

### clearAll



```php
PageCacheModule::clearAll(  )
```



* This method is **static**.



---

### renderPageCache



```php
PageCacheModule::renderPageCache(  )
```



* This method is **static**.



---

### minifyHTML



```php
PageCacheModule::minifyHTML(  $html )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$html` | **** |  |




---

### isGZIPAccepted



```php
PageCacheModule::isGZIPAccepted(  ): boolean
```



* This method is **static**.



---

### getModulesRoot

WARNING! Formats a root path in the modules dir. Not facade root.

```php
PageCacheModule::getModulesRoot( null $relativePath = NULL ): mixed|string
```

Used internally to create admin stuff.

* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **null** |  |




---

### hasExpired

Has current indexed page file expired?

```php
PageCacheModule::hasExpired(  ): boolean
```



* This method is **static**.



---

### isWPCacheEnabled



```php
PageCacheModule::isWPCacheEnabled(  ): boolean
```



* This method is **static**.



---

### doesWPAdvancedCacheFileExists



```php
PageCacheModule::doesWPAdvancedCacheFileExists(  ): boolean
```



* This method is **static**.



---

### getInstance



```php
PageCacheModule::getInstance(  ): \tutomvc\wp\pagecache\PageCacheFacade
```



* This method is **static**.



---

### isIgnoreCacheMode

Ignore cache mode is set to true if you are logged in.

```php
PageCacheModule::isIgnoreCacheMode(  ): boolean
```



* This method is **static**.



---

### getCurrentIndexHTML



```php
PageCacheModule::getCurrentIndexHTML(  ): string
```



* This method is **static**.



---

### getCurrentIndexHTMLGZ



```php
PageCacheModule::getCurrentIndexHTMLGZ(  ): string
```



* This method is **static**.



---

### getCacheTemplatePath



```php
PageCacheModule::getCacheTemplatePath(  ): string
```



* This method is **static**.



---

### getOriginalTemplateInclude



```php
PageCacheModule::getOriginalTemplateInclude(  ): string
```



* This method is **static**.



---

### setOriginalTemplateInclude



```php
PageCacheModule::setOriginalTemplateInclude( string $originalTemplateInclude )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$originalTemplateInclude` | **string** |  |




---

### getPageCachePath



```php
PageCacheModule::getPageCachePath(  ): string
```



* This method is **static**.



---

### getExpireTimeInSeconds



```php
PageCacheModule::getExpireTimeInSeconds(  ): integer
```



* This method is **static**.



---

### clearByURI



```php
PageCacheModule::clearByURI(  $uri,  $recursively = FALSE )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$uri` | **** |  |
| `$recursively` | **** |  |




---

### getCurrentURL



```php
PageCacheModule::getCurrentURL(  ): mixed
```



* This method is **static**.



---

## PageCacheProxy





* Full name: \tutomvc\wp\pagecache\model\proxy\PageCacheProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
PageCacheProxy::__construct(  )
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
PageCacheProxy::onRegister(  )
```







---

### add



```php
PageCacheProxy::add(  $html,  $keyIgnored = NULL,  $overrideIgnored = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$html` | **** |  |
| `$keyIgnored` | **** |  |
| `$overrideIgnored` | **** |  |




---

### delete



```php
PageCacheProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
PageCacheProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
PageCacheProxy::count(  )
```







---

### get



```php
PageCacheProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
PageCacheProxy::getMap(  )
```







---

### getName



```php
PageCacheProxy::getName(  )
```







---

### initializeFacadeKey



```php
PageCacheProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
PageCacheProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
PageCacheProxy::getFacadeKey(  ): mixed
```







---

### listIndexes



```php
PageCacheProxy::listIndexes(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### clearByURI



```php
PageCacheProxy::clearByURI(  $uri,  $recursively = FALSE )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$uri` | **** |  |
| `$recursively` | **** |  |




---

### clearAll



```php
PageCacheProxy::clearAll(  )
```







---

## PostType





* Full name: \tutomvc\wp\posttype\PostType
* Parent class: \tutomvc\core\model\NameObject


### __construct



```php
PostType::__construct(  $name,  $arguments = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |
| `$arguments` | **** |  |




---

### getName



```php
PostType::getName(  ): string
```







---

### setName



```php
PostType::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getPublicSlug



```php
PostType::getPublicSlug(  $postTypeName )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postTypeName` | **** |  |




---

### addColumn



```php
PostType::addColumn( \tutomvc\wp\core\model\vo\WPAdminColumn $column )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **\tutomvc\wp\core\model\vo\WPAdminColumn** |  |




---

### setArg



```php
PostType::setArg(  $name,  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |
| `$value` | **** |  |




---

### getArg



```php
PostType::getArg(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### setArgs



```php
PostType::setArgs(  $arguments )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$arguments` | **** |  |




---

### getArgs



```php
PostType::getArgs(  )
```







---

### getMessages



```php
PostType::getMessages(  ): array|null
```







---

### setMessages



```php
PostType::setMessages( array $messages )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$messages` | **array** |  |




---

### filter_insert_post_data

This hook is fired before data is saved for this post type.

```php
PostType::filter_insert_post_data( array $data, array $postArray ): array
```

Override for custom validation.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |
| `$postArray` | **array** | The $_POST array |




---

### filter_default_title

Filter the default post title initially used in the "Write Post" form.

```php
PostType::filter_default_title( string $title, \WP_Post $post ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** | Default post title. |
| `$post` | **\WP_Post** | Post object. |




---

### filter_messages



```php
PostType::filter_messages(  $messages )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$messages` | **** |  |




---

### action_insert

Fires once a post has been saved.

```php
PostType::action_insert( integer $postID, \WP_Post $post, boolean $update )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **integer** | Post ID. |
| `$post` | **\WP_Post** | Post object. |
| `$update` | **boolean** | Whether this is an existing post being updated or not. |




---

### action_load_admin_page



```php
PostType::action_load_admin_page(  )
```







---

### action_save



```php
PostType::action_save(  $postID,  $post,  $update )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |
| `$post` | **** |  |
| `$update` | **** |  |




---

### action_updated



```php
PostType::action_updated(  $postID,  $postAfter,  $postBefore )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |
| `$postAfter` | **** |  |
| `$postBefore` | **** |  |




---

### action_pre_update



```php
PostType::action_pre_update(  $postID,  $data )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |
| `$data` | **** |  |




---

### filter_manage_columns



```php
PostType::filter_manage_columns(  $columns )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columns` | **** |  |




---

### filter_manage_sortable_columns



```php
PostType::filter_manage_sortable_columns(  $columns )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columns` | **** |  |




---

### action_custom_column



```php
PostType::action_custom_column(  $columnName,  $postID )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columnName` | **** |  |
| `$postID` | **** |  |




---

## PostTypeModule





* Full name: \tutomvc\wp\posttype\PostTypeModule


### add



```php
PostTypeModule::add( \tutomvc\wp\posttype\PostType $postType )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postType` | **\tutomvc\wp\posttype\PostType** |  |




---

### getInstance



```php
PostTypeModule::getInstance(  )
```



* This method is **static**.



---

### getProxy



```php
PostTypeModule::getProxy(  )
```



* This method is **static**.



---

## PostTypeModuleFacade

Class Facade



* Full name: \tutomvc\wp\posttype\PostTypeModuleFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
PostTypeModuleFacade::__construct(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
PostTypeModuleFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
PostTypeModuleFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
PostTypeModuleFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
PostTypeModuleFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
PostTypeModuleFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
PostTypeModuleFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
PostTypeModuleFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
PostTypeModuleFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
PostTypeModuleFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
PostTypeModuleFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
PostTypeModuleFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
PostTypeModuleFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
PostTypeModuleFacade::getKey(  )
```







---

### setURL



```php
PostTypeModuleFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
PostTypeModuleFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
PostTypeModuleFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
PostTypeModuleFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
PostTypeModuleFacade::onRegister(  )
```







---

### getCacheDriver



```php
PostTypeModuleFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
PostTypeModuleFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

## PostTypeProxy





* Full name: \tutomvc\wp\posttype\PostTypeProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
PostTypeProxy::__construct(  )
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
PostTypeProxy::onRegister(  )
```







---

### add



```php
PostTypeProxy::add( mixed $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **mixed** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### delete



```php
PostTypeProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
PostTypeProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
PostTypeProxy::count(  )
```







---

### get



```php
PostTypeProxy::get(  $key ): \tutomvc\wp\posttype\PostType|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
PostTypeProxy::getMap(  )
```







---

### getName



```php
PostTypeProxy::getName(  )
```







---

### initializeFacadeKey



```php
PostTypeProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
PostTypeProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
PostTypeProxy::getFacadeKey(  ): mixed
```







---

### init



```php
PostTypeProxy::init(  )
```







---

### admin_init



```php
PostTypeProxy::admin_init(  )
```







---

### current_screen



```php
PostTypeProxy::current_screen(  )
```







---

### post_updated



```php
PostTypeProxy::post_updated(  $postID,  $postAfter,  $postBefore )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |
| `$postAfter` | **** |  |
| `$postBefore` | **** |  |




---

### pre_post_update



```php
PostTypeProxy::pre_post_update(  $postID,  $data )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |
| `$data` | **** |  |




---

### wp_insert_post



```php
PostTypeProxy::wp_insert_post(  $postID,  $post,  $update )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |
| `$post` | **** |  |
| `$update` | **** |  |




---

### default_title



```php
PostTypeProxy::default_title( string $post_title, \WP_Post $post ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$post_title` | **string** |  |
| `$post` | **\WP_Post** |  |




---

### wp_insert_post_data



```php
PostTypeProxy::wp_insert_post_data( array $data, array $postarr ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |
| `$postarr` | **array** |  |




---

### post_updated_messages



```php
PostTypeProxy::post_updated_messages(  $messages )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$messages` | **** |  |




---

## Proxy





* Full name: \tutomvc\wp\core\model\proxy\Proxy
* Parent class: \tutomvc\wp\core\CoreClass


### initializeFacadeKey



```php
Proxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
Proxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
Proxy::onRegister(  )
```







---

### getFacadeKey



```php
Proxy::getFacadeKey(  ): mixed
```







---

### __construct



```php
Proxy::__construct(  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### add



```php
Proxy::add( mixed $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **mixed** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### delete



```php
Proxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
Proxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
Proxy::count(  )
```







---

### get



```php
Proxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
Proxy::getMap(  )
```







---

### getName



```php
Proxy::getName(  )
```







---

## SavePostAction





* Full name: \tutomvc\wp\metabox\SavePostAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
SavePostAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
SavePostAction::register(  )
```







---

### remove



```php
SavePostAction::remove(  )
```







---

### execute



```php
SavePostAction::execute(  )
```







---

### setName



```php
SavePostAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
SavePostAction::getName(  )
```







---

### setExecutionLimit



```php
SavePostAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
SavePostAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
SavePostAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
SavePostAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
SavePostAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
SavePostAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
SavePostAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
SavePostAction::onRegister(  )
```







---

### getFacadeKey



```php
SavePostAction::getFacadeKey(  ): mixed
```







---

## Select2FormInput

Advanced select-element with text-input. Dependant on external javascript library. Good for tagging-like-select.



* Full name: \tutomvc\core\form\inputs\Select2FormInput
* Parent class: \tutomvc\core\form\inputs\SelectFormInput

**See Also:**

* https://select2.github.io/ 

### __construct



```php
Select2FormInput::__construct(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### addOption



```php
Select2FormInput::addOption(  $label,  $value, null $groupLabel = NULL, null $title = NULL, boolean $disabled = FALSE ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label` | **** |  |
| `$value` | **** |  |
| `$groupLabel` | **null** |  |
| `$title` | **null** |  |
| `$disabled` | **boolean** |  |




---

### removeOption

Remove single option.

```php
Select2FormInput::removeOption(  $optionValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$optionValue` | **** |  |




---

### removeOptions

Remove all options.

```php
Select2FormInput::removeOptions(  )
```







---

### getOptions



```php
Select2FormInput::getOptions(  ): array
```







---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
Select2FormInput::formatFormElementOutput(  ): string
```







---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
Select2FormInput::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### setValue

The value.

```php
Select2FormInput::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
Select2FormInput::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### isValueSet



```php
Select2FormInput::isValueSet( string $value ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **string** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
Select2FormInput::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
Select2FormInput::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getFormElementAttributes



```php
Select2FormInput::getFormElementAttributes(  )
```







---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
Select2FormInput::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
Select2FormInput::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getType



```php
Select2FormInput::getType(  ): string
```







---

### setType

The type-attr of the element.

```php
Select2FormInput::setType( string $type ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** |  |




---

### isReadOnly



```php
Select2FormInput::isReadOnly(  ): boolean
```







---

### setReadOnly

Will add the readonly-attr.

```php
Select2FormInput::setReadOnly( boolean $readOnly ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$readOnly` | **boolean** |  |




---

### getPlaceholder



```php
Select2FormInput::getPlaceholder(  ): string
```







---

### setPlaceholder

Will add the placeholder-attr.

```php
Select2FormInput::setPlaceholder( string $placeholder ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$placeholder` | **string** |  |




---

### getAccept



```php
Select2FormInput::getAccept(  ): mixed
```







---

### setAccept

Specifies the types of files acceptable. Only if type is set to "file".

```php
Select2FormInput::setAccept( string $accept ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$accept` | **string** | file_extension &#124; audio/* video/* image/* &#124; media_type |




---

### isAutocomplete



```php
Select2FormInput::isAutocomplete(  ): boolean
```







---

### setAutocomplete

Will add the autocomplete-attr.

```php
Select2FormInput::setAutocomplete( boolean $autocomplete ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autocomplete` | **boolean** |  |




---

### getSubmittedFile

Look for the element name in $_FILES IF this is a file-input-type.

```php
Select2FormInput::getSubmittedFile(  ): null|array
```







---

### isAutofocus



```php
Select2FormInput::isAutofocus(  ): boolean
```







---

### setAutofocus

Will add the autofocus-attr.

```php
Select2FormInput::setAutofocus( boolean $autofocus ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autofocus` | **boolean** |  |




---

### getMin



```php
Select2FormInput::getMin(  ): mixed
```







---

### setMin

Will add the min-attr for date- and number-type.

```php
Select2FormInput::setMin( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $min ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMax



```php
Select2FormInput::getMax(  ): mixed
```







---

### setMax

Will add the max-attr for date- and number-type.

```php
Select2FormInput::setMax( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $max ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$max` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMaxlength



```php
Select2FormInput::getMaxlength(  ): mixed
```







---

### setMaxlength

Will add the maxlength-attr.

```php
Select2FormInput::setMaxlength( \tutomvc\core\form\inputs\number $maxlength ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$maxlength` | **\tutomvc\core\form\inputs\number** |  |




---

### isMultiple



```php
Select2FormInput::isMultiple(  ): mixed
```







---

### setMultiple

Will add the multiple-attr and manipulate {@link setSingle}

```php
Select2FormInput::setMultiple( boolean $multiple ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$multiple` | **boolean** |  |




---

### getPattern



```php
Select2FormInput::getPattern(  ): mixed
```







---

### setPattern

Will add the pattern-attr.

```php
Select2FormInput::setPattern( \tutomvc\core\form\inputs\regexp $pattern ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pattern` | **\tutomvc\core\form\inputs\regexp** |  |




---

### isRequired



```php
Select2FormInput::isRequired(  ): boolean
```







---

### setRequired

Will add the required-attr.

```php
Select2FormInput::setRequired( boolean $required ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$required` | **boolean** |  |




---

### getAlt



```php
Select2FormInput::getAlt(  ): mixed
```







---

### setAlt

Specifies an alternate text for images (only for type="image")

```php
Select2FormInput::setAlt( string $alt ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$alt` | **string** |  |




---

### isChecked

For checkboxes.

```php
Select2FormInput::isChecked(  ): boolean
```







---

### isDisabled



```php
Select2FormInput::isDisabled(  ): boolean
```







---

### setDisabled

Will add the disabled-attr.

```php
Select2FormInput::setDisabled( boolean $disabled ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$disabled` | **boolean** |  |




---

### getSize



```php
Select2FormInput::getSize(  ): \tutomvc\core\form\inputs\number
```







---

### setSize

Specifies the width, in characters.

```php
Select2FormInput::setSize( \tutomvc\core\form\inputs\number $size ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **\tutomvc\core\form\inputs\number** |  |




---

### getSrc



```php
Select2FormInput::getSrc(  ): string|null
```







---

### setSrc

Specifies the URL of the image to use as a submit button (only for type="image")
Will add the src-attr.

```php
Select2FormInput::setSrc( string $src ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** |  |




---

### getStep



```php
Select2FormInput::getStep(  ): mixed
```







---

### setStep

Specifies the legal number intervals for an input field.

```php
Select2FormInput::setStep( mixed $step ): $this
```

Will add the step-attr.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$step` | **mixed** |  |




---

### getWidth



```php
Select2FormInput::getWidth(  ): mixed
```







---

### setWidth

Specifies the width of an input-element (only for type="image")
Will add the width-attr.

```php
Select2FormInput::setWidth( mixed $width ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **mixed** | Pixels |




---

### getHeight



```php
Select2FormInput::getHeight(  ): mixed
```







---

### setHeight

Specifies the height of an input-element (only for type="image")
Will add the height-attr.

```php
Select2FormInput::setHeight( mixed $height ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **mixed** | Pixels |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
Select2FormInput::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
Select2FormInput::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
Select2FormInput::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
Select2FormInput::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
Select2FormInput::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
Select2FormInput::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
Select2FormInput::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
Select2FormInput::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
Select2FormInput::reset(  )
```







---

### clearError

Removes error message for user.

```php
Select2FormInput::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
Select2FormInput::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
Select2FormInput::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
Select2FormInput::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
Select2FormInput::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
Select2FormInput::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributesAsString



```php
Select2FormInput::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
Select2FormInput::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
Select2FormInput::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
Select2FormInput::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
Select2FormInput::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
Select2FormInput::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
Select2FormInput::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
Select2FormInput::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
Select2FormInput::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
Select2FormInput::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### hasParent

Is this a nested form element?

```php
Select2FormInput::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
Select2FormInput::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
Select2FormInput::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getValidationMethod



```php
Select2FormInput::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
Select2FormInput::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
Select2FormInput::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
Select2FormInput::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
Select2FormInput::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
Select2FormInput::getName(  ): string
```







---

### getSelect2Options



```php
Select2FormInput::getSelect2Options(  ): array
```







---

### setSelect2Options

This will be parsed as JSON object to the select2-factory method.

```php
Select2FormInput::setSelect2Options( array $select2Options )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$select2Options` | **array** |  |



**See Also:**

* https://select2.github.io/examples.html 

---

## SelectFormInput

A select element.



* Full name: \tutomvc\core\form\inputs\SelectFormInput
* Parent class: \tutomvc\core\form\inputs\FormInput


### __construct

SelectFormInput constructor.

```php
SelectFormInput::__construct( string $name,  $title, null $description = NULL, boolean $single = TRUE, boolean $readonly = FALSE, string $placeholder = &quot;&quot; )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **** |  |
| `$description` | **null** |  |
| `$single` | **boolean** |  |
| `$readonly` | **boolean** |  |
| `$placeholder` | **string** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
SelectFormInput::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
SelectFormInput::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
SelectFormInput::formatFormElementOutput(  ): string
```







---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
SelectFormInput::getFormElementAttributes(  ): array
```







---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
SelectFormInput::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
SelectFormInput::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### setValue

The value.

```php
SelectFormInput::setValue( array|null $value ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **array&#124;null** |  |




---

### getType



```php
SelectFormInput::getType(  ): string
```







---

### setType

The type-attr of the element.

```php
SelectFormInput::setType( string $type ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** |  |




---

### isReadOnly



```php
SelectFormInput::isReadOnly(  ): boolean
```







---

### setReadOnly

Will add the readonly-attr.

```php
SelectFormInput::setReadOnly( boolean $readOnly ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$readOnly` | **boolean** |  |




---

### getPlaceholder



```php
SelectFormInput::getPlaceholder(  ): string
```







---

### setPlaceholder

Will add the placeholder-attr.

```php
SelectFormInput::setPlaceholder( string $placeholder ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$placeholder` | **string** |  |




---

### getAccept



```php
SelectFormInput::getAccept(  ): mixed
```







---

### setAccept

Specifies the types of files acceptable. Only if type is set to "file".

```php
SelectFormInput::setAccept( string $accept ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$accept` | **string** | file_extension &#124; audio/* video/* image/* &#124; media_type |




---

### isAutocomplete



```php
SelectFormInput::isAutocomplete(  ): boolean
```







---

### setAutocomplete

Will add the autocomplete-attr.

```php
SelectFormInput::setAutocomplete( boolean $autocomplete ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autocomplete` | **boolean** |  |




---

### getSubmittedFile

Look for the element name in $_FILES IF this is a file-input-type.

```php
SelectFormInput::getSubmittedFile(  ): null|array
```







---

### isAutofocus



```php
SelectFormInput::isAutofocus(  ): boolean
```







---

### setAutofocus

Will add the autofocus-attr.

```php
SelectFormInput::setAutofocus( boolean $autofocus ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autofocus` | **boolean** |  |




---

### getMin



```php
SelectFormInput::getMin(  ): mixed
```







---

### setMin

Will add the min-attr for date- and number-type.

```php
SelectFormInput::setMin( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $min ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMax



```php
SelectFormInput::getMax(  ): mixed
```







---

### setMax

Will add the max-attr for date- and number-type.

```php
SelectFormInput::setMax( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $max ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$max` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMaxlength



```php
SelectFormInput::getMaxlength(  ): mixed
```







---

### setMaxlength

Will add the maxlength-attr.

```php
SelectFormInput::setMaxlength( \tutomvc\core\form\inputs\number $maxlength ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$maxlength` | **\tutomvc\core\form\inputs\number** |  |




---

### isMultiple



```php
SelectFormInput::isMultiple(  ): mixed
```







---

### setMultiple

Will add the multiple-attr and manipulate {@link setSingle}

```php
SelectFormInput::setMultiple( boolean $multiple ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$multiple` | **boolean** |  |




---

### getPattern



```php
SelectFormInput::getPattern(  ): mixed
```







---

### setPattern

Will add the pattern-attr.

```php
SelectFormInput::setPattern( \tutomvc\core\form\inputs\regexp $pattern ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pattern` | **\tutomvc\core\form\inputs\regexp** |  |




---

### isRequired



```php
SelectFormInput::isRequired(  ): boolean
```







---

### setRequired

Will add the required-attr.

```php
SelectFormInput::setRequired( boolean $required ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$required` | **boolean** |  |




---

### getAlt



```php
SelectFormInput::getAlt(  ): mixed
```







---

### setAlt

Specifies an alternate text for images (only for type="image")

```php
SelectFormInput::setAlt( string $alt ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$alt` | **string** |  |




---

### isChecked

For checkboxes.

```php
SelectFormInput::isChecked(  ): boolean
```







---

### isDisabled



```php
SelectFormInput::isDisabled(  ): boolean
```







---

### setDisabled

Will add the disabled-attr.

```php
SelectFormInput::setDisabled( boolean $disabled ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$disabled` | **boolean** |  |




---

### getSize



```php
SelectFormInput::getSize(  ): \tutomvc\core\form\inputs\number
```







---

### setSize

Specifies the width, in characters.

```php
SelectFormInput::setSize( \tutomvc\core\form\inputs\number $size ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **\tutomvc\core\form\inputs\number** |  |




---

### getSrc



```php
SelectFormInput::getSrc(  ): string|null
```







---

### setSrc

Specifies the URL of the image to use as a submit button (only for type="image")
Will add the src-attr.

```php
SelectFormInput::setSrc( string $src ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** |  |




---

### getStep



```php
SelectFormInput::getStep(  ): mixed
```







---

### setStep

Specifies the legal number intervals for an input field.

```php
SelectFormInput::setStep( mixed $step ): $this
```

Will add the step-attr.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$step` | **mixed** |  |




---

### getWidth



```php
SelectFormInput::getWidth(  ): mixed
```







---

### setWidth

Specifies the width of an input-element (only for type="image")
Will add the width-attr.

```php
SelectFormInput::setWidth( mixed $width ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **mixed** | Pixels |




---

### getHeight



```php
SelectFormInput::getHeight(  ): mixed
```







---

### setHeight

Specifies the height of an input-element (only for type="image")
Will add the height-attr.

```php
SelectFormInput::setHeight( mixed $height ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **mixed** | Pixels |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
SelectFormInput::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
SelectFormInput::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
SelectFormInput::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
SelectFormInput::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
SelectFormInput::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
SelectFormInput::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
SelectFormInput::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
SelectFormInput::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
SelectFormInput::reset(  )
```







---

### clearError

Removes error message for user.

```php
SelectFormInput::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
SelectFormInput::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
SelectFormInput::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
SelectFormInput::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
SelectFormInput::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
SelectFormInput::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributesAsString



```php
SelectFormInput::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
SelectFormInput::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
SelectFormInput::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
SelectFormInput::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
SelectFormInput::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
SelectFormInput::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
SelectFormInput::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
SelectFormInput::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
SelectFormInput::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getValue



```php
SelectFormInput::getValue( null|callback $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **null&#124;callback** |  |




---

### getDefaultValue



```php
SelectFormInput::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue



```php
SelectFormInput::setDefaultValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### hasParent

Is this a nested form element?

```php
SelectFormInput::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
SelectFormInput::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
SelectFormInput::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getValidationMethod



```php
SelectFormInput::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
SelectFormInput::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
SelectFormInput::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
SelectFormInput::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
SelectFormInput::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
SelectFormInput::getName(  ): string
```







---

### addOption



```php
SelectFormInput::addOption(  $label,  $value, null $groupLabel = NULL, null $title = NULL, boolean $disabled = FALSE ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label` | **** |  |
| `$value` | **** |  |
| `$groupLabel` | **null** |  |
| `$title` | **null** |  |
| `$disabled` | **boolean** |  |




---

### removeOption

Remove single option.

```php
SelectFormInput::removeOption(  $optionValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$optionValue` | **** |  |




---

### removeOptions

Remove all options.

```php
SelectFormInput::removeOptions(  )
```







---

### getOptions



```php
SelectFormInput::getOptions(  ): array
```







---

### isValueSet



```php
SelectFormInput::isValueSet( string $value ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **string** |  |




---

## SelectPickerFormInput

Advanced select-element with search ability. Dependant on external javascript library. Good dropdown with ability to customize.



* Full name: \tutomvc\core\form\inputs\SelectPickerFormInput
* Parent class: \tutomvc\core\form\inputs\SelectFormInput

**See Also:**

* http://silviomoreto.github.io/bootstrap-select/ 

### __construct



```php
SelectPickerFormInput::__construct(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### addOption



```php
SelectPickerFormInput::addOption(  $label,  $value, null $groupLabel = NULL, null $title = NULL, boolean $disabled = FALSE ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label` | **** |  |
| `$value` | **** |  |
| `$groupLabel` | **null** |  |
| `$title` | **null** |  |
| `$disabled` | **boolean** |  |




---

### removeOption

Remove single option.

```php
SelectPickerFormInput::removeOption(  $optionValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$optionValue` | **** |  |




---

### removeOptions

Remove all options.

```php
SelectPickerFormInput::removeOptions(  )
```







---

### getOptions



```php
SelectPickerFormInput::getOptions(  ): array
```







---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
SelectPickerFormInput::formatFormElementOutput(  ): string
```







---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
SelectPickerFormInput::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### setValue

The value.

```php
SelectPickerFormInput::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
SelectPickerFormInput::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### isValueSet



```php
SelectPickerFormInput::isValueSet( string $value ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **string** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
SelectPickerFormInput::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
SelectPickerFormInput::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getFormElementAttributes



```php
SelectPickerFormInput::getFormElementAttributes(  )
```







---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
SelectPickerFormInput::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
SelectPickerFormInput::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getType



```php
SelectPickerFormInput::getType(  ): string
```







---

### setType

The type-attr of the element.

```php
SelectPickerFormInput::setType( string $type ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** |  |




---

### isReadOnly



```php
SelectPickerFormInput::isReadOnly(  ): boolean
```







---

### setReadOnly

Will add the readonly-attr.

```php
SelectPickerFormInput::setReadOnly( boolean $readOnly ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$readOnly` | **boolean** |  |




---

### getPlaceholder



```php
SelectPickerFormInput::getPlaceholder(  ): string
```







---

### setPlaceholder

Will add the placeholder-attr.

```php
SelectPickerFormInput::setPlaceholder( string $placeholder ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$placeholder` | **string** |  |




---

### getAccept



```php
SelectPickerFormInput::getAccept(  ): mixed
```







---

### setAccept

Specifies the types of files acceptable. Only if type is set to "file".

```php
SelectPickerFormInput::setAccept( string $accept ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$accept` | **string** | file_extension &#124; audio/* video/* image/* &#124; media_type |




---

### isAutocomplete



```php
SelectPickerFormInput::isAutocomplete(  ): boolean
```







---

### setAutocomplete

Will add the autocomplete-attr.

```php
SelectPickerFormInput::setAutocomplete( boolean $autocomplete ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autocomplete` | **boolean** |  |




---

### getSubmittedFile

Look for the element name in $_FILES IF this is a file-input-type.

```php
SelectPickerFormInput::getSubmittedFile(  ): null|array
```







---

### isAutofocus



```php
SelectPickerFormInput::isAutofocus(  ): boolean
```







---

### setAutofocus

Will add the autofocus-attr.

```php
SelectPickerFormInput::setAutofocus( boolean $autofocus ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autofocus` | **boolean** |  |




---

### getMin



```php
SelectPickerFormInput::getMin(  ): mixed
```







---

### setMin

Will add the min-attr for date- and number-type.

```php
SelectPickerFormInput::setMin( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $min ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMax



```php
SelectPickerFormInput::getMax(  ): mixed
```







---

### setMax

Will add the max-attr for date- and number-type.

```php
SelectPickerFormInput::setMax( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $max ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$max` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMaxlength



```php
SelectPickerFormInput::getMaxlength(  ): mixed
```







---

### setMaxlength

Will add the maxlength-attr.

```php
SelectPickerFormInput::setMaxlength( \tutomvc\core\form\inputs\number $maxlength ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$maxlength` | **\tutomvc\core\form\inputs\number** |  |




---

### isMultiple



```php
SelectPickerFormInput::isMultiple(  ): mixed
```







---

### setMultiple

Will add the multiple-attr and manipulate {@link setSingle}

```php
SelectPickerFormInput::setMultiple( boolean $multiple ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$multiple` | **boolean** |  |




---

### getPattern



```php
SelectPickerFormInput::getPattern(  ): mixed
```







---

### setPattern

Will add the pattern-attr.

```php
SelectPickerFormInput::setPattern( \tutomvc\core\form\inputs\regexp $pattern ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pattern` | **\tutomvc\core\form\inputs\regexp** |  |




---

### isRequired



```php
SelectPickerFormInput::isRequired(  ): boolean
```







---

### setRequired

Will add the required-attr.

```php
SelectPickerFormInput::setRequired( boolean $required ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$required` | **boolean** |  |




---

### getAlt



```php
SelectPickerFormInput::getAlt(  ): mixed
```







---

### setAlt

Specifies an alternate text for images (only for type="image")

```php
SelectPickerFormInput::setAlt( string $alt ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$alt` | **string** |  |




---

### isChecked

For checkboxes.

```php
SelectPickerFormInput::isChecked(  ): boolean
```







---

### isDisabled



```php
SelectPickerFormInput::isDisabled(  ): boolean
```







---

### setDisabled

Will add the disabled-attr.

```php
SelectPickerFormInput::setDisabled( boolean $disabled ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$disabled` | **boolean** |  |




---

### getSize



```php
SelectPickerFormInput::getSize(  ): \tutomvc\core\form\inputs\number
```







---

### setSize

Specifies the width, in characters.

```php
SelectPickerFormInput::setSize( \tutomvc\core\form\inputs\number $size ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **\tutomvc\core\form\inputs\number** |  |




---

### getSrc



```php
SelectPickerFormInput::getSrc(  ): string|null
```







---

### setSrc

Specifies the URL of the image to use as a submit button (only for type="image")
Will add the src-attr.

```php
SelectPickerFormInput::setSrc( string $src ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** |  |




---

### getStep



```php
SelectPickerFormInput::getStep(  ): mixed
```







---

### setStep

Specifies the legal number intervals for an input field.

```php
SelectPickerFormInput::setStep( mixed $step ): $this
```

Will add the step-attr.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$step` | **mixed** |  |




---

### getWidth



```php
SelectPickerFormInput::getWidth(  ): mixed
```







---

### setWidth

Specifies the width of an input-element (only for type="image")
Will add the width-attr.

```php
SelectPickerFormInput::setWidth( mixed $width ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **mixed** | Pixels |




---

### getHeight



```php
SelectPickerFormInput::getHeight(  ): mixed
```







---

### setHeight

Specifies the height of an input-element (only for type="image")
Will add the height-attr.

```php
SelectPickerFormInput::setHeight( mixed $height ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **mixed** | Pixels |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
SelectPickerFormInput::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
SelectPickerFormInput::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
SelectPickerFormInput::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
SelectPickerFormInput::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
SelectPickerFormInput::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
SelectPickerFormInput::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
SelectPickerFormInput::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
SelectPickerFormInput::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
SelectPickerFormInput::reset(  )
```







---

### clearError

Removes error message for user.

```php
SelectPickerFormInput::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
SelectPickerFormInput::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
SelectPickerFormInput::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
SelectPickerFormInput::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
SelectPickerFormInput::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
SelectPickerFormInput::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributesAsString



```php
SelectPickerFormInput::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
SelectPickerFormInput::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
SelectPickerFormInput::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
SelectPickerFormInput::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
SelectPickerFormInput::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
SelectPickerFormInput::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
SelectPickerFormInput::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
SelectPickerFormInput::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
SelectPickerFormInput::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
SelectPickerFormInput::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### hasParent

Is this a nested form element?

```php
SelectPickerFormInput::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
SelectPickerFormInput::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
SelectPickerFormInput::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getValidationMethod



```php
SelectPickerFormInput::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
SelectPickerFormInput::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
SelectPickerFormInput::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
SelectPickerFormInput::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
SelectPickerFormInput::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
SelectPickerFormInput::getName(  ): string
```







---

### setOptionSubtext



```php
SelectPickerFormInput::setOptionSubtext(  $optionValue,  $subtext = &quot;&quot; )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$optionValue` | **** |  |
| `$subtext` | **** |  |




---

### setOptionContent



```php
SelectPickerFormInput::setOptionContent(  $optionValue,  $content )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$optionValue` | **** |  |
| `$content` | **** |  |




---

### isLiveSearchEnabled



```php
SelectPickerFormInput::isLiveSearchEnabled(  ): boolean
```







---

### setLiveSearchEnabled



```php
SelectPickerFormInput::setLiveSearchEnabled( boolean $_liveSearchEnabled ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$_liveSearchEnabled` | **boolean** |  |




---

### isShowSubtext



```php
SelectPickerFormInput::isShowSubtext(  ): boolean
```







---

### setShowSubtext



```php
SelectPickerFormInput::setShowSubtext( boolean $showSubtext )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$showSubtext` | **boolean** |  |




---

## Settings

FissileFormGroup is a FormGroup that can clone itself - like a fission - but without factoring more instances of the same class.

FissileFormGroup just clones the value map.

* Full name: \tutomvc\wp\settings\Settings
* Parent class: \tutomvc\core\form\groups\FissileFormGroup


### __construct



```php
Settings::__construct( string $name,  $pageName, null $title = NULL, null $description = NULL,  $min = 1,  $max = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$pageName` | **** |  |
| `$title` | **null** |  |
| `$description` | **null** |  |
| `$min` | **** |  |
| `$max` | **** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
Settings::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### resetFissions



```php
Settings::resetFissions(  )
```







---

### count



```php
Settings::count(  )
```







---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
Settings::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\{@link - getElementName}

---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
Settings::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### switchToFission



```php
Settings::switchToFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
Settings::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
Settings::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
Settings::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
Settings::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### hasReachedMax



```php
Settings::hasReachedMax(  )
```







---

### setSingle

Whether this form element just contains a single input of data.

```php
Settings::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getMaximumFissions



```php
Settings::getMaximumFissions(  ): integer
```







---

### setMaximumFissions

Max amount of duplications.

```php
Settings::setMaximumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### getMinimumFissions



```php
Settings::getMinimumFissions(  ): integer
```







---

### setMinimumFissions

Minimum amount of duplications.

```php
Settings::setMinimumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### setCurrentValueToFission

Set current value to fissions at the specified index.

```php
Settings::setCurrentValueToFission( null|integer $atIndex = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$atIndex` | **null&#124;integer** | Current index if NULL |




---

### setValueByFission



```php
Settings::setValueByFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### setFissionsValue



```php
Settings::setFissionsValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getFissionsValue



```php
Settings::getFissionsValue(  $call_user_func = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
Settings::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getFissionsValueFlatten



```php
Settings::getFissionsValueFlatten( callable|null $call_user_func = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getFissionValueAt



```php
Settings::getFissionValueAt(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### getErrors

Returns nested array of errors.

```php
Settings::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### addFormElement



```php
Settings::addFormElement( \tutomvc\core\form\FormElement $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
Settings::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
Settings::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### formatRootElementName



```php
Settings::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
Settings::formatFormElementOutput(  ): string
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
Settings::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### reset

Resets value and clear errors.

```php
Settings::reset(  )
```







---

### clearErrors

Remove errors.

```php
Settings::clearErrors(  )
```







---

### getFlatErrors

Returns flat array of errors.

```php
Settings::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
Settings::getFormElements(  ): array
```







---

### setFormElements



```php
Settings::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
Settings::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
Settings::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### setValue

The value.

```php
Settings::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
Settings::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
Settings::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getNameAsParent



```php
Settings::getNameAsParent(  ): string
```







---

### setParentName

If this form element is nested, it will have a parent name.

```php
Settings::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### setIndex

Will be used if this single is set to false.

```php
Settings::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
Settings::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
Settings::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
Settings::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
Settings::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
Settings::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
Settings::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
Settings::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
Settings::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### clearError

Removes error message for user.

```php
Settings::clearError(  )
```







---

### setLabel

Label / title.

```php
Settings::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
Settings::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
Settings::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
Settings::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
Settings::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
Settings::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
Settings::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
Settings::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
Settings::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### getIndex



```php
Settings::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setName



```php
Settings::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
Settings::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
Settings::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
Settings::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
Settings::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getParentName



```php
Settings::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
Settings::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
Settings::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
Settings::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
Settings::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### setErrorMessage

Error message for the user.

```php
Settings::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
Settings::getName(  ): string
```







---

### register



```php
Settings::register(  )
```







---

### sanitize

Core function. Runs before data is saved to the database.

```php
Settings::sanitize(  $value ): array|mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |



**See Also:**

* http://wpseek.com/function/sanitize_option/ 

---

### render



```php
Settings::render(  $args )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$args` | **** |  |




---

### renderField



```php
Settings::renderField(  )
```







---

### getPageName



```php
Settings::getPageName(  ): string
```







---

### setPageName



```php
Settings::setPageName( string $menuSlug ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$menuSlug` | **string** |  |




---

### isAutoload



```php
Settings::isAutoload(  ): boolean
```







---

### setAutoload



```php
Settings::setAutoload( boolean $autoload ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autoload` | **boolean** |  |




---

### getSectionName



```php
Settings::getSectionName(  ): string
```







---

### getGroupName



```php
Settings::getGroupName(  ): mixed|string
```







---

## SettingsModule

Created by PhpStorm.

User: johannesbuvnas
Date: 10/05/15
Time: 08:34

* Full name: \tutomvc\wp\settings\SettingsModule


### add



```php
SettingsModule::add( \tutomvc\wp\settings\Settings $settings ): \tutomvc\wp\settings\SettingsModuleFacade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$settings` | **\tutomvc\wp\settings\Settings** |  |




---

### get



```php
SettingsModule::get(  $settingsName ): \tutomvc\wp\settings\Settings|null
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$settingsName` | **** |  |




---

### getInstance



```php
SettingsModule::getInstance(  ): \tutomvc\wp\settings\SettingsModuleFacade
```



* This method is **static**.



---

### getProxy



```php
SettingsModule::getProxy(  ): \tutomvc\wp\settings\SettingsProxy
```



* This method is **static**.



---

## SettingsModuleFacade

Created by PhpStorm.

User: johannesbuvnas
Date: 10/05/15
Time: 08:34

* Full name: \tutomvc\wp\settings\SettingsModuleFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
SettingsModuleFacade::__construct(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
SettingsModuleFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
SettingsModuleFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
SettingsModuleFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
SettingsModuleFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
SettingsModuleFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
SettingsModuleFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
SettingsModuleFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
SettingsModuleFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
SettingsModuleFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
SettingsModuleFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
SettingsModuleFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
SettingsModuleFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
SettingsModuleFacade::getKey(  )
```







---

### setURL



```php
SettingsModuleFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
SettingsModuleFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
SettingsModuleFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
SettingsModuleFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
SettingsModuleFacade::onRegister(  )
```







---

### getCacheDriver



```php
SettingsModuleFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
SettingsModuleFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

## SettingsProxy





* Full name: \tutomvc\wp\settings\SettingsProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
SettingsProxy::__construct(  )
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
SettingsProxy::onRegister(  )
```







---

### add



```php
SettingsProxy::add( \tutomvc\wp\settings\Settings $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **\tutomvc\wp\settings\Settings** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### delete



```php
SettingsProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
SettingsProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
SettingsProxy::count(  )
```







---

### get



```php
SettingsProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
SettingsProxy::getMap(  )
```







---

### getName



```php
SettingsProxy::getName(  )
```







---

### initializeFacadeKey



```php
SettingsProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
SettingsProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
SettingsProxy::getFacadeKey(  ): mixed
```







---

### registerAll



```php
SettingsProxy::registerAll(  )
```







---

## SetupAdvancedCacheAction





* Full name: \tutomvc\wp\pagecache\controller\actions\SetupAdvancedCacheAction
* Parent class: \tutomvc\wp\core\controller\command\ActionCommand


### __construct



```php
SetupAdvancedCacheAction::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### register

Override.

```php
SetupAdvancedCacheAction::register(  )
```







---

### remove



```php
SetupAdvancedCacheAction::remove(  )
```







---

### execute



```php
SetupAdvancedCacheAction::execute(  )
```







---

### setName



```php
SetupAdvancedCacheAction::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
SetupAdvancedCacheAction::getName(  )
```







---

### setExecutionLimit



```php
SetupAdvancedCacheAction::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
SetupAdvancedCacheAction::getExecutionLimit(  )
```







---

### getExecutionCount



```php
SetupAdvancedCacheAction::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
SetupAdvancedCacheAction::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
SetupAdvancedCacheAction::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
SetupAdvancedCacheAction::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
SetupAdvancedCacheAction::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister



```php
SetupAdvancedCacheAction::onRegister(  )
```







---

### getFacadeKey



```php
SetupAdvancedCacheAction::getFacadeKey(  ): mixed
```







---

## ShortcodeCommand





* Full name: \tutomvc\wp\core\controller\command\ShortcodeCommand
* Parent class: \tutomvc\wp\core\controller\command\Command


### register

Override.

```php
ShortcodeCommand::register(  )
```







---

### execute

Override.

```php
ShortcodeCommand::execute(  )
```







---

### remove



```php
ShortcodeCommand::remove(  )
```







---

### setName



```php
ShortcodeCommand::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
ShortcodeCommand::getName(  )
```







---

### setExecutionLimit



```php
ShortcodeCommand::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
ShortcodeCommand::getExecutionLimit(  )
```







---

### getExecutionCount



```php
ShortcodeCommand::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
ShortcodeCommand::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
ShortcodeCommand::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
ShortcodeCommand::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
ShortcodeCommand::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
ShortcodeCommand::onRegister(  )
```







---

### getFacadeKey



```php
ShortcodeCommand::getFacadeKey(  ): mixed
```







---

## SystemApp





* Full name: \tutomvc\wp\system\SystemApp


### getInstance



```php
SystemApp::getInstance(  )
```



* This method is **static**.



---

## SystemAppFacade

Class SystemAppFacade



* Full name: \tutomvc\wp\SystemAppFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
SystemAppFacade::__construct(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
SystemAppFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
SystemAppFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
SystemAppFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
SystemAppFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
SystemAppFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
SystemAppFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
SystemAppFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
SystemAppFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
SystemAppFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
SystemAppFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
SystemAppFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
SystemAppFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
SystemAppFacade::getKey(  )
```







---

### setURL



```php
SystemAppFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
SystemAppFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
SystemAppFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
SystemAppFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
SystemAppFacade::onRegister(  )
```







---

### getCacheDriver



```php
SystemAppFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
SystemAppFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

## Taxonomy





* Full name: \tutomvc\wp\taxonomy\Taxonomy
* Parent class: \tutomvc\core\model\NameObject


### __construct



```php
Taxonomy::__construct(  $name,  $objectTypes,  $args )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |
| `$objectTypes` | **** |  |
| `$args` | **** |  |




---

### getName



```php
Taxonomy::getName(  ): string
```







---

### setName



```php
Taxonomy::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### wp_register



```php
Taxonomy::wp_register(  )
```







---

### wp_render



```php
Taxonomy::wp_render(  $post,  $taxonomy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$post` | **** |  |
| `$taxonomy` | **** |  |




---

### wp_filter_manage_columns



```php
Taxonomy::wp_filter_manage_columns(  $columns )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columns` | **** |  |




---

### wp_action_manage_custom_column



```php
Taxonomy::wp_action_manage_custom_column(  $out,  $columnName,  $termID )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$out` | **** |  |
| `$columnName` | **** |  |
| `$termID` | **** |  |




---

### addColumn



```php
Taxonomy::addColumn( \tutomvc\wp\taxonomy\WPAdminTaxonomyColumn $column )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **\tutomvc\wp\taxonomy\WPAdminTaxonomyColumn** |  |




---

### getColumn



```php
Taxonomy::getColumn(  $columnName ): null|\tutomvc\wp\core\model\vo\WPAdminColumn
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$columnName` | **** |  |




---

### getObjectTypes



```php
Taxonomy::getObjectTypes(  ): array
```







---

### setObjectTypes



```php
Taxonomy::setObjectTypes( array $objectTypes )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$objectTypes` | **array** |  |




---

### getArgs



```php
Taxonomy::getArgs(  ): array
```







---

### setArgs



```php
Taxonomy::setArgs( array $args ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$args` | **array** |  |



**See Also:**

* https://codex.wordpress.org/Function_Reference/register_taxonomy 

---

### setArg



```php
Taxonomy::setArg( string $arg, mixed $value ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$arg` | **string** |  |
| `$value` | **mixed** |  |




---

### getArg



```php
Taxonomy::getArg(  $arg ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$arg` | **** |  |




---

## TaxonomyModule

Created by PhpStorm.

User: johannesbuvnas
Date: 10/05/15
Time: 08:34

* Full name: \tutomvc\wp\taxonomy\TaxonomyModule


### add



```php
TaxonomyModule::add(  $taxonomy ): \tutomvc\wp\taxonomy\TaxonomyModuleFacade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$taxonomy` | **** |  |




---

### getInstance



```php
TaxonomyModule::getInstance(  ): \tutomvc\wp\taxonomy\TaxonomyModuleFacade
```



* This method is **static**.



---

### getProxy



```php
TaxonomyModule::getProxy(  ): \tutomvc\wp\taxonomy\TaxonomyProxy
```



* This method is **static**.



---

## TaxonomyModuleFacade

Class Facade



* Full name: \tutomvc\wp\taxonomy\TaxonomyModuleFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
TaxonomyModuleFacade::__construct(  )
```







---

### prepModel

Override.

```php
TaxonomyModuleFacade::prepModel(  )
```







---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
TaxonomyModuleFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
TaxonomyModuleFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
TaxonomyModuleFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
TaxonomyModuleFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
TaxonomyModuleFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
TaxonomyModuleFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
TaxonomyModuleFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
TaxonomyModuleFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
TaxonomyModuleFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
TaxonomyModuleFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
TaxonomyModuleFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
TaxonomyModuleFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
TaxonomyModuleFacade::getKey(  )
```







---

### setURL



```php
TaxonomyModuleFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
TaxonomyModuleFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
TaxonomyModuleFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
TaxonomyModuleFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
TaxonomyModuleFacade::onRegister(  )
```







---

### getCacheDriver



```php
TaxonomyModuleFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
TaxonomyModuleFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

## TaxonomyProxy





* Full name: \tutomvc\wp\taxonomy\TaxonomyProxy
* Parent class: \tutomvc\wp\core\model\proxy\Proxy


### __construct



```php
TaxonomyProxy::__construct(  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### onRegister

Called by the framework when registered and in the facade scope.

```php
TaxonomyProxy::onRegister(  )
```







---

### add



```php
TaxonomyProxy::add( mixed $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **mixed** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### delete



```php
TaxonomyProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
TaxonomyProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### count



```php
TaxonomyProxy::count(  )
```







---

### get



```php
TaxonomyProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getMap



```php
TaxonomyProxy::getMap(  )
```







---

### getName



```php
TaxonomyProxy::getName(  )
```







---

### initializeFacadeKey



```php
TaxonomyProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
TaxonomyProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
TaxonomyProxy::getFacadeKey(  ): mixed
```







---

### init



```php
TaxonomyProxy::init(  )
```







---

## TemplateIncludeFilter





* Full name: \tutomvc\wp\pagecache\controller\filters\TemplateIncludeFilter
* Parent class: \tutomvc\wp\core\controller\command\FilterCommand


### register

Override.

```php
TemplateIncludeFilter::register(  )
```







---

### remove



```php
TemplateIncludeFilter::remove(  )
```







---

### __construct



```php
TemplateIncludeFilter::__construct(  $priority = 10,  $acceptedArguments = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$priority` | **** |  |
| `$acceptedArguments` | **** |  |




---

### execute



```php
TemplateIncludeFilter::execute(  )
```







---

### setName



```php
TemplateIncludeFilter::setName(  $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getName



```php
TemplateIncludeFilter::getName(  )
```







---

### setExecutionLimit



```php
TemplateIncludeFilter::setExecutionLimit(  $limit )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **** |  |




---

### getExecutionLimit



```php
TemplateIncludeFilter::getExecutionLimit(  )
```







---

### getExecutionCount



```php
TemplateIncludeFilter::getExecutionCount(  )
```







---

### hasReachedExecutionLimit



```php
TemplateIncludeFilter::hasReachedExecutionLimit(  )
```







---

### onBeforeExecution



```php
TemplateIncludeFilter::onBeforeExecution(  )
```







---

### initializeFacadeKey



```php
TemplateIncludeFilter::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
TemplateIncludeFilter::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### onRegister



```php
TemplateIncludeFilter::onRegister(  )
```







---

### getFacadeKey



```php
TemplateIncludeFilter::getFacadeKey(  ): mixed
```







---

## TextAreaFormInput

Textarea form element.



* Full name: \tutomvc\core\form\inputs\TextAreaFormInput
* Parent class: \tutomvc\core\form\inputs\FormInput


### __construct



```php
TextAreaFormInput::__construct( string $name,  $title,  $description = NULL,  $readonly = FALSE,  $placeholder = &quot;&quot;,  $rows = 5 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **** |  |
| `$description` | **** |  |
| `$readonly` | **** |  |
| `$placeholder` | **** |  |
| `$rows` | **** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
TextAreaFormInput::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
TextAreaFormInput::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
TextAreaFormInput::formatFormElementOutput(  ): string
```







---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
TextAreaFormInput::getFormElementAttributes(  ): array
```







---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
TextAreaFormInput::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
TextAreaFormInput::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### setValue

The value.

```php
TextAreaFormInput::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getType



```php
TextAreaFormInput::getType(  ): string
```







---

### setType

The type-attr of the element.

```php
TextAreaFormInput::setType( string $type ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** |  |




---

### isReadOnly



```php
TextAreaFormInput::isReadOnly(  ): boolean
```







---

### setReadOnly

Will add the readonly-attr.

```php
TextAreaFormInput::setReadOnly( boolean $readOnly ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$readOnly` | **boolean** |  |




---

### getPlaceholder



```php
TextAreaFormInput::getPlaceholder(  ): string
```







---

### setPlaceholder

Will add the placeholder-attr.

```php
TextAreaFormInput::setPlaceholder( string $placeholder ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$placeholder` | **string** |  |




---

### getAccept



```php
TextAreaFormInput::getAccept(  ): mixed
```







---

### setAccept

Specifies the types of files acceptable. Only if type is set to "file".

```php
TextAreaFormInput::setAccept( string $accept ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$accept` | **string** | file_extension &#124; audio/* video/* image/* &#124; media_type |




---

### isAutocomplete



```php
TextAreaFormInput::isAutocomplete(  ): boolean
```







---

### setAutocomplete

Will add the autocomplete-attr.

```php
TextAreaFormInput::setAutocomplete( boolean $autocomplete ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autocomplete` | **boolean** |  |




---

### getSubmittedFile

Look for the element name in $_FILES IF this is a file-input-type.

```php
TextAreaFormInput::getSubmittedFile(  ): null|array
```







---

### isAutofocus



```php
TextAreaFormInput::isAutofocus(  ): boolean
```







---

### setAutofocus

Will add the autofocus-attr.

```php
TextAreaFormInput::setAutofocus( boolean $autofocus ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autofocus` | **boolean** |  |




---

### getMin



```php
TextAreaFormInput::getMin(  ): mixed
```







---

### setMin

Will add the min-attr for date- and number-type.

```php
TextAreaFormInput::setMin( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $min ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMax



```php
TextAreaFormInput::getMax(  ): mixed
```







---

### setMax

Will add the max-attr for date- and number-type.

```php
TextAreaFormInput::setMax( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $max ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$max` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMaxlength



```php
TextAreaFormInput::getMaxlength(  ): mixed
```







---

### setMaxlength

Will add the maxlength-attr.

```php
TextAreaFormInput::setMaxlength( \tutomvc\core\form\inputs\number $maxlength ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$maxlength` | **\tutomvc\core\form\inputs\number** |  |




---

### isMultiple



```php
TextAreaFormInput::isMultiple(  ): mixed
```







---

### setMultiple

Will add the multiple-attr and manipulate {@link setSingle}

```php
TextAreaFormInput::setMultiple( boolean $multiple ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$multiple` | **boolean** |  |




---

### getPattern



```php
TextAreaFormInput::getPattern(  ): mixed
```







---

### setPattern

Will add the pattern-attr.

```php
TextAreaFormInput::setPattern( \tutomvc\core\form\inputs\regexp $pattern ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pattern` | **\tutomvc\core\form\inputs\regexp** |  |




---

### isRequired



```php
TextAreaFormInput::isRequired(  ): boolean
```







---

### setRequired

Will add the required-attr.

```php
TextAreaFormInput::setRequired( boolean $required ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$required` | **boolean** |  |




---

### getAlt



```php
TextAreaFormInput::getAlt(  ): mixed
```







---

### setAlt

Specifies an alternate text for images (only for type="image")

```php
TextAreaFormInput::setAlt( string $alt ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$alt` | **string** |  |




---

### isChecked

For checkboxes.

```php
TextAreaFormInput::isChecked(  ): boolean
```







---

### isDisabled



```php
TextAreaFormInput::isDisabled(  ): boolean
```







---

### setDisabled

Will add the disabled-attr.

```php
TextAreaFormInput::setDisabled( boolean $disabled ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$disabled` | **boolean** |  |




---

### getSize



```php
TextAreaFormInput::getSize(  ): \tutomvc\core\form\inputs\number
```







---

### setSize

Specifies the width, in characters.

```php
TextAreaFormInput::setSize( \tutomvc\core\form\inputs\number $size ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **\tutomvc\core\form\inputs\number** |  |




---

### getSrc



```php
TextAreaFormInput::getSrc(  ): string|null
```







---

### setSrc

Specifies the URL of the image to use as a submit button (only for type="image")
Will add the src-attr.

```php
TextAreaFormInput::setSrc( string $src ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** |  |




---

### getStep



```php
TextAreaFormInput::getStep(  ): mixed
```







---

### setStep

Specifies the legal number intervals for an input field.

```php
TextAreaFormInput::setStep( mixed $step ): $this
```

Will add the step-attr.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$step` | **mixed** |  |




---

### getWidth



```php
TextAreaFormInput::getWidth(  ): mixed
```







---

### setWidth

Specifies the width of an input-element (only for type="image")
Will add the width-attr.

```php
TextAreaFormInput::setWidth( mixed $width ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **mixed** | Pixels |




---

### getHeight



```php
TextAreaFormInput::getHeight(  ): mixed
```







---

### setHeight

Specifies the height of an input-element (only for type="image")
Will add the height-attr.

```php
TextAreaFormInput::setHeight( mixed $height ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **mixed** | Pixels |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
TextAreaFormInput::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
TextAreaFormInput::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
TextAreaFormInput::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
TextAreaFormInput::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
TextAreaFormInput::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
TextAreaFormInput::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
TextAreaFormInput::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
TextAreaFormInput::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
TextAreaFormInput::reset(  )
```







---

### clearError

Removes error message for user.

```php
TextAreaFormInput::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
TextAreaFormInput::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
TextAreaFormInput::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
TextAreaFormInput::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
TextAreaFormInput::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
TextAreaFormInput::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributesAsString



```php
TextAreaFormInput::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
TextAreaFormInput::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
TextAreaFormInput::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
TextAreaFormInput::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
TextAreaFormInput::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
TextAreaFormInput::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
TextAreaFormInput::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
TextAreaFormInput::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
TextAreaFormInput::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getValue



```php
TextAreaFormInput::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getDefaultValue



```php
TextAreaFormInput::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
TextAreaFormInput::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
TextAreaFormInput::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
TextAreaFormInput::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
TextAreaFormInput::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getValidationMethod



```php
TextAreaFormInput::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
TextAreaFormInput::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
TextAreaFormInput::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
TextAreaFormInput::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
TextAreaFormInput::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
TextAreaFormInput::getName(  ): string
```







---

### getRows



```php
TextAreaFormInput::getRows(  ): integer
```







---

### setRows

Will add the rows-attr. It's the height attribute of textareas.

```php
TextAreaFormInput::setRows( integer $rows )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rows` | **integer** |  |




---

## TutoMVC





* Full name: \tutomvc\wp\TutoMVC


### initialize

Initializie.

```php
TutoMVC::initialize(  )
```



* This method is **static**.



---

### startup



```php
TutoMVC::startup( \tutomvc\wp\core\facade\Facade $facade ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getRoot



```php
TutoMVC::getRoot(  $relativePath = NULL )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### getDocumentRoot



```php
TutoMVC::getDocumentRoot(  $relativePath = NULL )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### getWPRelativeRoot



```php
TutoMVC::getWPRelativeRoot(  $relativePath = NULL )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### getURL



```php
TutoMVC::getURL(  $relativePath = NULL )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### getVersion



```php
TutoMVC::getVersion(  )
```



* This method is **static**.



---

### getPackageAsJSON



```php
TutoMVC::getPackageAsJSON(  $param = NULL )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$param` | **** |  |




---

## URLUtil





* Full name: \tutomvc\core\utils\URLUtil


### formatCurrentURL



```php
URLUtil::formatCurrentURL(  )
```



* This method is **static**.



---

## ValueObject





* Full name: \tutomvc\core\model\ValueObject
* Parent class: \tutomvc\core\model\NameObject


### __construct



```php
ValueObject::__construct(  $name,  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |
| `$value` | **** |  |




---

### getName



```php
ValueObject::getName(  ): string
```







---

### setName



```php
ValueObject::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### setValue



```php
ValueObject::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
ValueObject::getValue(  )
```







---

## View





* Full name: \tutomvc\wp\core\view\View


### __construct



```php
View::__construct(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getInstance



```php
View::getInstance(  $key )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
View::render( string $viewComponent, null|string $name = NULL, array $dataProvider = array(), boolean $returnOutput = FALSE ): string|boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$viewComponent` | **string** |  |
| `$name` | **null&#124;string** |  |
| `$dataProvider` | **array** |  |
| `$returnOutput` | **boolean** |  |




---

### getViewComponentRealpath



```php
View::getViewComponentRealpath(  $relativeFilePath, null|string $name = NULL ): null|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativeFilePath` | **** |  |
| `$name` | **null&#124;string** |  |




---

## ViewCacheFacade

Class Facade



* Full name: \tutomvc\wp\viewcache\ViewCacheFacade
* Parent class: \tutomvc\wp\core\facade\Facade


### __construct



```php
ViewCacheFacade::__construct(  $cacheExpirationTimeInSeconds )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheExpirationTimeInSeconds` | **** |  |




---

### registerModule

Modules will inherit the root, cache driver from it's parent.

```php
ViewCacheFacade::registerModule( \tutomvc\wp\core\facade\Facade $facade ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$facade` | **\tutomvc\wp\core\facade\Facade** |  |




---

### getInstance



```php
ViewCacheFacade::getInstance(  $key ): \tutomvc\wp\core\facade\Facade
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### render



```php
ViewCacheFacade::render( string $relativePath, null|string $name = NULL, array $dataProvider = array(), boolean|FALSE $returnOutput = FALSE ): boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **string** | File path. Relative to facade's root. Can be an absolute file path as well. |
| `$name` | **null&#124;string** | Optional name of view component. {$relativePath}-{$name}.php |
| `$dataProvider` | **array** | Data to send to view component. |
| `$returnOutput` | **boolean&#124;FALSE** |  |




---

### isViewComponent



```php
ViewCacheFacade::isViewComponent(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### getViewComponentRealpath



```php
ViewCacheFacade::getViewComponentRealpath(  $relativePath,  $name = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **** |  |




---

### registerCommand



```php
ViewCacheFacade::registerCommand( string $commandName, \tutomvc\wp\core\controller\command\Command $command )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |
| `$command` | **\tutomvc\wp\core\controller\command\Command** |  |




---

### getCommand



```php
ViewCacheFacade::getCommand(  $commandName ): NULL|\tutomvc\wp\core\controller\command\Command
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **** |  |




---

### removeCommand



```php
ViewCacheFacade::removeCommand( string $commandName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### hasCommand



```php
ViewCacheFacade::hasCommand( string $commandName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$commandName` | **string** |  |




---

### registerProxy



```php
ViewCacheFacade::registerProxy( \tutomvc\wp\core\model\proxy\Proxy $proxy )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxy` | **\tutomvc\wp\core\model\proxy\Proxy** |  |




---

### hasProxy



```php
ViewCacheFacade::hasProxy(  $proxyName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getProxy



```php
ViewCacheFacade::getProxy(  $proxyName ): null|\tutomvc\wp\core\model\proxy\Proxy
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$proxyName` | **** |  |




---

### getKey

Get key.

```php
ViewCacheFacade::getKey(  )
```







---

### setURL



```php
ViewCacheFacade::setURL( string $url )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **string** |  |




---

### getURL



```php
ViewCacheFacade::getURL(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### setRoot



```php
ViewCacheFacade::setRoot( string $root )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$root` | **string** |  |




---

### getRoot



```php
ViewCacheFacade::getRoot(  $relativePath = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |




---

### onRegister

Called when the facade is registered within Tuto Framework and ready.

```php
ViewCacheFacade::onRegister(  )
```







---

### getCacheDriver



```php
ViewCacheFacade::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### setCacheDriver



```php
ViewCacheFacade::setCacheDriver( \tutomvc\wp\core\model\cache\ICacheDriver $cacheDriver )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheDriver` | **\tutomvc\wp\core\model\cache\ICacheDriver** |  |




---

### getViewCacheProxy



```php
ViewCacheFacade::getViewCacheProxy(  ): \tutomvc\wp\viewcache\model\proxy\ViewCacheProxy
```







---

## ViewCacheModule





* Full name: \tutomvc\wp\viewcache\ViewCacheModule


### render

Renders a file. If it exists in the cache, it will render the cached version.

```php
ViewCacheModule::render(  $relativePath, null $name = NULL, array $dataProvider = array(), boolean $returnOutput = FALSE ): boolean|mixed|null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$relativePath` | **** |  |
| `$name` | **null** |  |
| `$dataProvider` | **array** |  |
| `$returnOutput` | **boolean** |  |




---

### clearAll



```php
ViewCacheModule::clearAll(  )
```



* This method is **static**.



---

### getInstance



```php
ViewCacheModule::getInstance(  ): \tutomvc\wp\viewcache\ViewCacheFacade
```



* This method is **static**.



---

## ViewCacheProxy





* Full name: \tutomvc\wp\viewcache\model\proxy\ViewCacheProxy
* Parent class: \tutomvc\wp\core\model\proxy\CacheableProxy


### __construct



```php
ViewCacheProxy::__construct(  $cacheExpirationInSeconds )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheExpirationInSeconds` | **** |  |




---

### clear



```php
ViewCacheProxy::clear(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### clearAll



```php
ViewCacheProxy::clearAll(  )
```







---

### add



```php
ViewCacheProxy::add( mixed $item, null $key = NULL, boolean $override = FALSE ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$item` | **mixed** |  |
| `$key` | **null** |  |
| `$override` | **boolean** |  |




---

### get



```php
ViewCacheProxy::get(  $key ): mixed|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### delete



```php
ViewCacheProxy::delete(  $key ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### has



```php
ViewCacheProxy::has(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### setCacheExpirationTimeInSeconds



```php
ViewCacheProxy::setCacheExpirationTimeInSeconds( integer $cacheExpirationTimeInSeconds )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cacheExpirationTimeInSeconds` | **integer** |  |




---

### getCacheExpirationTimeInSeconds



```php
ViewCacheProxy::getCacheExpirationTimeInSeconds(  ): integer
```







---

### getCacheGroupName



```php
ViewCacheProxy::getCacheGroupName(  )
```







---

### getCacheDriver



```php
ViewCacheProxy::getCacheDriver(  ): \tutomvc\wp\core\model\cache\ICacheDriver
```







---

### onRegister

Called by the framework when registered and in the facade scope.

```php
ViewCacheProxy::onRegister(  )
```







---

### count



```php
ViewCacheProxy::count(  )
```







---

### getMap



```php
ViewCacheProxy::getMap(  )
```







---

### getName



```php
ViewCacheProxy::getName(  )
```







---

### initializeFacadeKey



```php
ViewCacheProxy::initializeFacadeKey(  $key )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** |  |




---

### getFacade



```php
ViewCacheProxy::getFacade(  ): \tutomvc\wp\core\facade\Facade
```







---

### getFacadeKey



```php
ViewCacheProxy::getFacadeKey(  ): mixed
```







---

### formatKey



```php
ViewCacheProxy::formatKey(  $requestURI,  $viewComponent,  $name,  $dataProvider )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$requestURI` | **** |  |
| `$viewComponent` | **** |  |
| `$name` | **** |  |
| `$dataProvider` | **** |  |




---

## WPAdminColumn





* Full name: \tutomvc\wp\core\model\vo\WPAdminColumn
* Parent class: \tutomvc\core\model\NameObject


### __construct



```php
WPAdminColumn::__construct(  $name,  $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |
| `$title` | **** |  |




---

### getName



```php
WPAdminColumn::getName(  ): string
```







---

### setName



```php
WPAdminColumn::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### render



```php
WPAdminColumn::render(  $postID )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$postID` | **** |  |




---

### getTitle



```php
WPAdminColumn::getTitle(  ): string
```







---

### setTitle



```php
WPAdminColumn::setTitle( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### isSortable



```php
WPAdminColumn::isSortable(  ): boolean
```







---

### setIsSortable



```php
WPAdminColumn::setIsSortable( boolean $isSortable )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$isSortable` | **boolean** |  |




---

## WPAdminTaxonomyColumn





* Full name: \tutomvc\wp\taxonomy\WPAdminTaxonomyColumn
* Parent class: \tutomvc\core\model\NameObject


### __construct



```php
WPAdminTaxonomyColumn::__construct(  $name,  $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |
| `$title` | **** |  |




---

### getName



```php
WPAdminTaxonomyColumn::getName(  ): string
```







---

### setName



```php
WPAdminTaxonomyColumn::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### render



```php
WPAdminTaxonomyColumn::render(  $taxonomy,  $termID )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$taxonomy` | **** |  |
| `$termID` | **** |  |




---

### getTitle



```php
WPAdminTaxonomyColumn::getTitle(  ): mixed
```







---

### setTitle



```php
WPAdminTaxonomyColumn::setTitle( mixed $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **mixed** |  |




---

## WPAttachmentFormInput

A select element.



* Full name: \tutomvc\wp\form\inputs\WPAttachmentFormInput
* Parent class: \tutomvc\core\form\inputs\SelectFormInput


### __construct

SelectFormInput constructor.

```php
WPAttachmentFormInput::__construct( string $name,  $title, null $description,  $max = -1,  $type = self::TYPE_WPMEDIA_ALL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **** |  |
| `$description` | **null** |  |
| `$max` | **** |  |
| `$type` | **** |  |




---

### addOption



```php
WPAttachmentFormInput::addOption(  $label,  $value, null $groupLabel = NULL, null $title = NULL, boolean $disabled = FALSE ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label` | **** |  |
| `$value` | **** |  |
| `$groupLabel` | **null** |  |
| `$title` | **null** |  |
| `$disabled` | **boolean** |  |




---

### removeOption

Remove single option.

```php
WPAttachmentFormInput::removeOption(  $optionValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$optionValue` | **** |  |




---

### removeOptions

Remove all options.

```php
WPAttachmentFormInput::removeOptions(  )
```







---

### getOptions



```php
WPAttachmentFormInput::getOptions(  ): array
```







---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
WPAttachmentFormInput::formatFormElementOutput(  ): string
```







---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
WPAttachmentFormInput::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### setValue

The value.

```php
WPAttachmentFormInput::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
WPAttachmentFormInput::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### isValueSet



```php
WPAttachmentFormInput::isValueSet( string $value ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **string** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
WPAttachmentFormInput::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
WPAttachmentFormInput::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
WPAttachmentFormInput::getFormElementAttributes(  ): array
```







---

### formatHeaderOutput



```php
WPAttachmentFormInput::formatHeaderOutput(  )
```







---

### formatFooterOutput



```php
WPAttachmentFormInput::formatFooterOutput(  )
```







---

### getType



```php
WPAttachmentFormInput::getType(  ): string
```







---

### setType

The type-attr of the element.

```php
WPAttachmentFormInput::setType( string $type ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** |  |




---

### isReadOnly



```php
WPAttachmentFormInput::isReadOnly(  ): boolean
```







---

### setReadOnly

Will add the readonly-attr.

```php
WPAttachmentFormInput::setReadOnly( boolean $readOnly ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$readOnly` | **boolean** |  |




---

### getPlaceholder



```php
WPAttachmentFormInput::getPlaceholder(  ): string
```







---

### setPlaceholder

Will add the placeholder-attr.

```php
WPAttachmentFormInput::setPlaceholder( string $placeholder ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$placeholder` | **string** |  |




---

### getAccept



```php
WPAttachmentFormInput::getAccept(  ): mixed
```







---

### setAccept

Specifies the types of files acceptable. Only if type is set to "file".

```php
WPAttachmentFormInput::setAccept( string $accept ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$accept` | **string** | file_extension &#124; audio/* video/* image/* &#124; media_type |




---

### isAutocomplete



```php
WPAttachmentFormInput::isAutocomplete(  ): boolean
```







---

### setAutocomplete

Will add the autocomplete-attr.

```php
WPAttachmentFormInput::setAutocomplete( boolean $autocomplete ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autocomplete` | **boolean** |  |




---

### getSubmittedFile

Look for the element name in $_FILES IF this is a file-input-type.

```php
WPAttachmentFormInput::getSubmittedFile(  ): null|array
```







---

### isAutofocus



```php
WPAttachmentFormInput::isAutofocus(  ): boolean
```







---

### setAutofocus

Will add the autofocus-attr.

```php
WPAttachmentFormInput::setAutofocus( boolean $autofocus ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autofocus` | **boolean** |  |




---

### getMin



```php
WPAttachmentFormInput::getMin(  ): mixed
```







---

### setMin

Will add the min-attr for date- and number-type.

```php
WPAttachmentFormInput::setMin( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $min ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMax



```php
WPAttachmentFormInput::getMax(  ): mixed
```







---

### setMax



```php
WPAttachmentFormInput::setMax(  $max )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$max` | **** |  |




---

### getMaxlength



```php
WPAttachmentFormInput::getMaxlength(  ): mixed
```







---

### setMaxlength

Will add the maxlength-attr.

```php
WPAttachmentFormInput::setMaxlength( \tutomvc\core\form\inputs\number $maxlength ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$maxlength` | **\tutomvc\core\form\inputs\number** |  |




---

### isMultiple



```php
WPAttachmentFormInput::isMultiple(  ): mixed
```







---

### setMultiple

Will add the multiple-attr and manipulate {@link setSingle}

```php
WPAttachmentFormInput::setMultiple( boolean $multiple ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$multiple` | **boolean** |  |




---

### getPattern



```php
WPAttachmentFormInput::getPattern(  ): mixed
```







---

### setPattern

Will add the pattern-attr.

```php
WPAttachmentFormInput::setPattern( \tutomvc\core\form\inputs\regexp $pattern ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pattern` | **\tutomvc\core\form\inputs\regexp** |  |




---

### isRequired



```php
WPAttachmentFormInput::isRequired(  ): boolean
```







---

### setRequired

Will add the required-attr.

```php
WPAttachmentFormInput::setRequired( boolean $required ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$required` | **boolean** |  |




---

### getAlt



```php
WPAttachmentFormInput::getAlt(  ): mixed
```







---

### setAlt

Specifies an alternate text for images (only for type="image")

```php
WPAttachmentFormInput::setAlt( string $alt ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$alt` | **string** |  |




---

### isChecked

For checkboxes.

```php
WPAttachmentFormInput::isChecked(  ): boolean
```







---

### isDisabled



```php
WPAttachmentFormInput::isDisabled(  ): boolean
```







---

### setDisabled

Will add the disabled-attr.

```php
WPAttachmentFormInput::setDisabled( boolean $disabled ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$disabled` | **boolean** |  |




---

### getSize



```php
WPAttachmentFormInput::getSize(  ): \tutomvc\core\form\inputs\number
```







---

### setSize

Specifies the width, in characters.

```php
WPAttachmentFormInput::setSize( \tutomvc\core\form\inputs\number $size ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **\tutomvc\core\form\inputs\number** |  |




---

### getSrc



```php
WPAttachmentFormInput::getSrc(  ): string|null
```







---

### setSrc

Specifies the URL of the image to use as a submit button (only for type="image")
Will add the src-attr.

```php
WPAttachmentFormInput::setSrc( string $src ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** |  |




---

### getStep



```php
WPAttachmentFormInput::getStep(  ): mixed
```







---

### setStep

Specifies the legal number intervals for an input field.

```php
WPAttachmentFormInput::setStep( mixed $step ): $this
```

Will add the step-attr.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$step` | **mixed** |  |




---

### getWidth



```php
WPAttachmentFormInput::getWidth(  ): mixed
```







---

### setWidth

Specifies the width of an input-element (only for type="image")
Will add the width-attr.

```php
WPAttachmentFormInput::setWidth( mixed $width ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **mixed** | Pixels |




---

### getHeight



```php
WPAttachmentFormInput::getHeight(  ): mixed
```







---

### setHeight

Specifies the height of an input-element (only for type="image")
Will add the height-attr.

```php
WPAttachmentFormInput::setHeight( mixed $height ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **mixed** | Pixels |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
WPAttachmentFormInput::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
WPAttachmentFormInput::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
WPAttachmentFormInput::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
WPAttachmentFormInput::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
WPAttachmentFormInput::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
WPAttachmentFormInput::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
WPAttachmentFormInput::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
WPAttachmentFormInput::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
WPAttachmentFormInput::reset(  )
```







---

### clearError

Removes error message for user.

```php
WPAttachmentFormInput::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
WPAttachmentFormInput::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
WPAttachmentFormInput::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
WPAttachmentFormInput::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
WPAttachmentFormInput::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
WPAttachmentFormInput::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributesAsString



```php
WPAttachmentFormInput::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
WPAttachmentFormInput::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
WPAttachmentFormInput::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
WPAttachmentFormInput::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
WPAttachmentFormInput::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
WPAttachmentFormInput::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
WPAttachmentFormInput::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
WPAttachmentFormInput::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
WPAttachmentFormInput::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
WPAttachmentFormInput::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### hasParent

Is this a nested form element?

```php
WPAttachmentFormInput::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
WPAttachmentFormInput::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
WPAttachmentFormInput::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getValidationMethod



```php
WPAttachmentFormInput::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
WPAttachmentFormInput::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
WPAttachmentFormInput::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
WPAttachmentFormInput::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
WPAttachmentFormInput::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
WPAttachmentFormInput::getName(  ): string
```







---

## WPAttachmentUtil





* Full name: \tutomvc\wp\utils\WPAttachmentUtil


### uploadAttachment

Uploads attachment from URL, returns WP attachment URL or WP Error object.

```php
WPAttachmentUtil::uploadAttachment(  $url,  $postID,  $description = NULL )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$url` | **** |  |
| `$postID` | **** |  |
| `$description` | **** |  |




---

### uploadAttachmentFromByteArray

Uploads attachment from data, returns WP attachment URL or WP Error object.

```php
WPAttachmentUtil::uploadAttachmentFromByteArray(  $fileName,  $byteArray,  $postID,  $description = NULL )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$fileName` | **** |  |
| `$byteArray` | **** |  |
| `$postID` | **** |  |
| `$description` | **** |  |




---

### uploadAttachmentFromData

Uploads attachment from data, returns WP attachment URL or WP Error object.

```php
WPAttachmentUtil::uploadAttachmentFromData(  $fileName,  $data,  $postID,  $description = NULL )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$fileName` | **** |  |
| `$data` | **** |  |
| `$postID` | **** |  |
| `$description` | **** |  |




---

## WPColorPickerFormInput

HTML element "input"



* Full name: \tutomvc\wp\form\inputs\WPColorPickerFormInput
* Parent class: \tutomvc\core\form\inputs\FormInput


### __construct



```php
WPColorPickerFormInput::__construct( string $name,  $title,  $description = &quot;&quot;,  $readonly = FALSE )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **** |  |
| `$description` | **** |  |
| `$readonly` | **** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
WPColorPickerFormInput::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
WPColorPickerFormInput::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
WPColorPickerFormInput::formatFormElementOutput(  ): string
```







---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
WPColorPickerFormInput::getFormElementAttributes(  ): array
```







---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
WPColorPickerFormInput::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
WPColorPickerFormInput::formatFooterOutput(  ): string
```







---

### setValue

The value.

```php
WPColorPickerFormInput::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getType



```php
WPColorPickerFormInput::getType(  ): string
```







---

### setType

The type-attr of the element.

```php
WPColorPickerFormInput::setType( string $type ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** |  |




---

### isReadOnly



```php
WPColorPickerFormInput::isReadOnly(  ): boolean
```







---

### setReadOnly

Will add the readonly-attr.

```php
WPColorPickerFormInput::setReadOnly( boolean $readOnly ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$readOnly` | **boolean** |  |




---

### getPlaceholder



```php
WPColorPickerFormInput::getPlaceholder(  ): string
```







---

### setPlaceholder

Will add the placeholder-attr.

```php
WPColorPickerFormInput::setPlaceholder( string $placeholder ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$placeholder` | **string** |  |




---

### getAccept



```php
WPColorPickerFormInput::getAccept(  ): mixed
```







---

### setAccept

Specifies the types of files acceptable. Only if type is set to "file".

```php
WPColorPickerFormInput::setAccept( string $accept ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$accept` | **string** | file_extension &#124; audio/* video/* image/* &#124; media_type |




---

### isAutocomplete



```php
WPColorPickerFormInput::isAutocomplete(  ): boolean
```







---

### setAutocomplete

Will add the autocomplete-attr.

```php
WPColorPickerFormInput::setAutocomplete( boolean $autocomplete ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autocomplete` | **boolean** |  |




---

### getSubmittedFile

Look for the element name in $_FILES IF this is a file-input-type.

```php
WPColorPickerFormInput::getSubmittedFile(  ): null|array
```







---

### isAutofocus



```php
WPColorPickerFormInput::isAutofocus(  ): boolean
```







---

### setAutofocus

Will add the autofocus-attr.

```php
WPColorPickerFormInput::setAutofocus( boolean $autofocus ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autofocus` | **boolean** |  |




---

### getMin



```php
WPColorPickerFormInput::getMin(  ): mixed
```







---

### setMin

Will add the min-attr for date- and number-type.

```php
WPColorPickerFormInput::setMin( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $min ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMax



```php
WPColorPickerFormInput::getMax(  ): mixed
```







---

### setMax

Will add the max-attr for date- and number-type.

```php
WPColorPickerFormInput::setMax( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $max ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$max` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMaxlength



```php
WPColorPickerFormInput::getMaxlength(  ): mixed
```







---

### setMaxlength

Will add the maxlength-attr.

```php
WPColorPickerFormInput::setMaxlength( \tutomvc\core\form\inputs\number $maxlength ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$maxlength` | **\tutomvc\core\form\inputs\number** |  |




---

### isMultiple



```php
WPColorPickerFormInput::isMultiple(  ): mixed
```







---

### setMultiple

Will add the multiple-attr and manipulate {@link setSingle}

```php
WPColorPickerFormInput::setMultiple( boolean $multiple ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$multiple` | **boolean** |  |




---

### getPattern



```php
WPColorPickerFormInput::getPattern(  ): mixed
```







---

### setPattern

Will add the pattern-attr.

```php
WPColorPickerFormInput::setPattern( \tutomvc\core\form\inputs\regexp $pattern ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pattern` | **\tutomvc\core\form\inputs\regexp** |  |




---

### isRequired



```php
WPColorPickerFormInput::isRequired(  ): boolean
```







---

### setRequired

Will add the required-attr.

```php
WPColorPickerFormInput::setRequired( boolean $required ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$required` | **boolean** |  |




---

### getAlt



```php
WPColorPickerFormInput::getAlt(  ): mixed
```







---

### setAlt

Specifies an alternate text for images (only for type="image")

```php
WPColorPickerFormInput::setAlt( string $alt ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$alt` | **string** |  |




---

### isChecked

For checkboxes.

```php
WPColorPickerFormInput::isChecked(  ): boolean
```







---

### isDisabled



```php
WPColorPickerFormInput::isDisabled(  ): boolean
```







---

### setDisabled

Will add the disabled-attr.

```php
WPColorPickerFormInput::setDisabled( boolean $disabled ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$disabled` | **boolean** |  |




---

### getSize



```php
WPColorPickerFormInput::getSize(  ): \tutomvc\core\form\inputs\number
```







---

### setSize

Specifies the width, in characters.

```php
WPColorPickerFormInput::setSize( \tutomvc\core\form\inputs\number $size ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **\tutomvc\core\form\inputs\number** |  |




---

### getSrc



```php
WPColorPickerFormInput::getSrc(  ): string|null
```







---

### setSrc

Specifies the URL of the image to use as a submit button (only for type="image")
Will add the src-attr.

```php
WPColorPickerFormInput::setSrc( string $src ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** |  |




---

### getStep



```php
WPColorPickerFormInput::getStep(  ): mixed
```







---

### setStep

Specifies the legal number intervals for an input field.

```php
WPColorPickerFormInput::setStep( mixed $step ): $this
```

Will add the step-attr.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$step` | **mixed** |  |




---

### getWidth



```php
WPColorPickerFormInput::getWidth(  ): mixed
```







---

### setWidth

Specifies the width of an input-element (only for type="image")
Will add the width-attr.

```php
WPColorPickerFormInput::setWidth( mixed $width ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **mixed** | Pixels |




---

### getHeight



```php
WPColorPickerFormInput::getHeight(  ): mixed
```







---

### setHeight

Specifies the height of an input-element (only for type="image")
Will add the height-attr.

```php
WPColorPickerFormInput::setHeight( mixed $height ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **mixed** | Pixels |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
WPColorPickerFormInput::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
WPColorPickerFormInput::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
WPColorPickerFormInput::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
WPColorPickerFormInput::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
WPColorPickerFormInput::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
WPColorPickerFormInput::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
WPColorPickerFormInput::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
WPColorPickerFormInput::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
WPColorPickerFormInput::reset(  )
```







---

### clearError

Removes error message for user.

```php
WPColorPickerFormInput::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
WPColorPickerFormInput::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
WPColorPickerFormInput::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
WPColorPickerFormInput::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
WPColorPickerFormInput::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
WPColorPickerFormInput::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributesAsString



```php
WPColorPickerFormInput::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
WPColorPickerFormInput::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
WPColorPickerFormInput::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
WPColorPickerFormInput::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
WPColorPickerFormInput::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
WPColorPickerFormInput::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
WPColorPickerFormInput::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
WPColorPickerFormInput::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
WPColorPickerFormInput::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getValue



```php
WPColorPickerFormInput::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getDefaultValue



```php
WPColorPickerFormInput::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
WPColorPickerFormInput::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
WPColorPickerFormInput::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
WPColorPickerFormInput::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
WPColorPickerFormInput::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getValidationMethod



```php
WPColorPickerFormInput::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
WPColorPickerFormInput::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
WPColorPickerFormInput::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
WPColorPickerFormInput::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
WPColorPickerFormInput::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
WPColorPickerFormInput::getName(  ): string
```







---

## WPEditorFormInput

Textarea form element.



* Full name: \tutomvc\wp\form\inputs\WPEditorFormInput
* Parent class: \tutomvc\core\form\inputs\TextAreaFormInput


### __construct



```php
WPEditorFormInput::__construct( string $name,  $title,  $description = NULL,  $args = array() )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **** |  |
| `$description` | **** |  |
| `$args` | **** |  |




---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
WPEditorFormInput::formatFormElementOutput(  ): string
```







---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
WPEditorFormInput::getFormElementAttributes(  ): array
```







---

### getRows



```php
WPEditorFormInput::getRows(  ): integer
```







---

### setRows

Will add the rows-attr. It's the height attribute of textareas.

```php
WPEditorFormInput::setRows( integer $rows )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rows` | **integer** |  |




---

### formatOutput

Generates the HTML for output. Including header-, error-, form- and footer- element.

```php
WPEditorFormInput::formatOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - getFormElement}* \tutomvc\core\form\{@link - getHeaderElement}* \tutomvc\core\form\{@link - getErrorMessageElement}* \tutomvc\core\form\{@link - getFooterElement}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
WPEditorFormInput::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
WPEditorFormInput::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
WPEditorFormInput::formatFooterOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### setValue

The value.

```php
WPEditorFormInput::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getType



```php
WPEditorFormInput::getType(  ): string
```







---

### setType

The type-attr of the element.

```php
WPEditorFormInput::setType( string $type ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** |  |




---

### isReadOnly



```php
WPEditorFormInput::isReadOnly(  ): boolean
```







---

### setReadOnly

Will add the readonly-attr.

```php
WPEditorFormInput::setReadOnly( boolean $readOnly ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$readOnly` | **boolean** |  |




---

### getPlaceholder



```php
WPEditorFormInput::getPlaceholder(  ): string
```







---

### setPlaceholder

Will add the placeholder-attr.

```php
WPEditorFormInput::setPlaceholder( string $placeholder ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$placeholder` | **string** |  |




---

### getAccept



```php
WPEditorFormInput::getAccept(  ): mixed
```







---

### setAccept

Specifies the types of files acceptable. Only if type is set to "file".

```php
WPEditorFormInput::setAccept( string $accept ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$accept` | **string** | file_extension &#124; audio/* video/* image/* &#124; media_type |




---

### isAutocomplete



```php
WPEditorFormInput::isAutocomplete(  ): boolean
```







---

### setAutocomplete

Will add the autocomplete-attr.

```php
WPEditorFormInput::setAutocomplete( boolean $autocomplete ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autocomplete` | **boolean** |  |




---

### getSubmittedFile

Look for the element name in $_FILES IF this is a file-input-type.

```php
WPEditorFormInput::getSubmittedFile(  ): null|array
```







---

### isAutofocus



```php
WPEditorFormInput::isAutofocus(  ): boolean
```







---

### setAutofocus

Will add the autofocus-attr.

```php
WPEditorFormInput::setAutofocus( boolean $autofocus ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$autofocus` | **boolean** |  |




---

### getMin



```php
WPEditorFormInput::getMin(  ): mixed
```







---

### setMin

Will add the min-attr for date- and number-type.

```php
WPEditorFormInput::setMin( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $min ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$min` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMax



```php
WPEditorFormInput::getMax(  ): mixed
```







---

### setMax

Will add the max-attr for date- and number-type.

```php
WPEditorFormInput::setMax( \tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $max ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$max` | **\tutomvc\core\form\inputs\number&#124;\tutomvc\core\form\inputs\date** |  |




---

### getMaxlength



```php
WPEditorFormInput::getMaxlength(  ): mixed
```







---

### setMaxlength

Will add the maxlength-attr.

```php
WPEditorFormInput::setMaxlength( \tutomvc\core\form\inputs\number $maxlength ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$maxlength` | **\tutomvc\core\form\inputs\number** |  |




---

### isMultiple



```php
WPEditorFormInput::isMultiple(  ): mixed
```







---

### setMultiple

Will add the multiple-attr and manipulate {@link setSingle}

```php
WPEditorFormInput::setMultiple( boolean $multiple ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$multiple` | **boolean** |  |




---

### getPattern



```php
WPEditorFormInput::getPattern(  ): mixed
```







---

### setPattern

Will add the pattern-attr.

```php
WPEditorFormInput::setPattern( \tutomvc\core\form\inputs\regexp $pattern ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$pattern` | **\tutomvc\core\form\inputs\regexp** |  |




---

### isRequired



```php
WPEditorFormInput::isRequired(  ): boolean
```







---

### setRequired

Will add the required-attr.

```php
WPEditorFormInput::setRequired( boolean $required ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$required` | **boolean** |  |




---

### getAlt



```php
WPEditorFormInput::getAlt(  ): mixed
```







---

### setAlt

Specifies an alternate text for images (only for type="image")

```php
WPEditorFormInput::setAlt( string $alt ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$alt` | **string** |  |




---

### isChecked

For checkboxes.

```php
WPEditorFormInput::isChecked(  ): boolean
```







---

### isDisabled



```php
WPEditorFormInput::isDisabled(  ): boolean
```







---

### setDisabled

Will add the disabled-attr.

```php
WPEditorFormInput::setDisabled( boolean $disabled ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$disabled` | **boolean** |  |




---

### getSize



```php
WPEditorFormInput::getSize(  ): \tutomvc\core\form\inputs\number
```







---

### setSize

Specifies the width, in characters.

```php
WPEditorFormInput::setSize( \tutomvc\core\form\inputs\number $size ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **\tutomvc\core\form\inputs\number** |  |




---

### getSrc



```php
WPEditorFormInput::getSrc(  ): string|null
```







---

### setSrc

Specifies the URL of the image to use as a submit button (only for type="image")
Will add the src-attr.

```php
WPEditorFormInput::setSrc( string $src ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$src` | **string** |  |




---

### getStep



```php
WPEditorFormInput::getStep(  ): mixed
```







---

### setStep

Specifies the legal number intervals for an input field.

```php
WPEditorFormInput::setStep( mixed $step ): $this
```

Will add the step-attr.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$step` | **mixed** |  |




---

### getWidth



```php
WPEditorFormInput::getWidth(  ): mixed
```







---

### setWidth

Specifies the width of an input-element (only for type="image")
Will add the width-attr.

```php
WPEditorFormInput::setWidth( mixed $width ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$width` | **mixed** | Pixels |




---

### getHeight



```php
WPEditorFormInput::getHeight(  ): mixed
```







---

### setHeight

Specifies the height of an input-element (only for type="image")
Will add the height-attr.

```php
WPEditorFormInput::setHeight( mixed $height ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$height` | **mixed** | Pixels |




---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
WPEditorFormInput::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
WPEditorFormInput::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
WPEditorFormInput::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
WPEditorFormInput::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
WPEditorFormInput::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
WPEditorFormInput::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
WPEditorFormInput::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

```php
WPEditorFormInput::parse( array $dataArray ): boolean
```

Same as setValue( $_POST[ name ] )


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |


**Return Value:**

TRUE if exists data, FALSE if no data exists.



---

### reset

Resets value and clear errors.

```php
WPEditorFormInput::reset(  )
```







---

### clearError

Removes error message for user.

```php
WPEditorFormInput::clearError(  )
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
WPEditorFormInput::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setLabel

Label / title.

```php
WPEditorFormInput::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
WPEditorFormInput::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
WPEditorFormInput::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
WPEditorFormInput::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributesAsString



```php
WPEditorFormInput::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
WPEditorFormInput::output(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
WPEditorFormInput::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
WPEditorFormInput::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Whether this form element just contains a single input of data.

```php
WPEditorFormInput::setSingle( boolean $single )
```

If not, the data/value usually is an array and the element name ends with [].


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$single` | **boolean** |  |




---

### getIndex



```php
WPEditorFormInput::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setIndex

Will be used if this single is set to false.

```php
WPEditorFormInput::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### setName



```php
WPEditorFormInput::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
WPEditorFormInput::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getValue



```php
WPEditorFormInput::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getDefaultValue



```php
WPEditorFormInput::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
WPEditorFormInput::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
WPEditorFormInput::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### setParentName

If this form element is nested, it will have a parent name.

```php
WPEditorFormInput::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### getParentName



```php
WPEditorFormInput::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getValidationMethod



```php
WPEditorFormInput::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
WPEditorFormInput::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
WPEditorFormInput::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
WPEditorFormInput::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### setErrorMessage

Error message for the user.

```php
WPEditorFormInput::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
WPEditorFormInput::getName(  ): string
```







---

### getArgs



```php
WPEditorFormInput::getArgs(  ): array
```







---

### setArgs



```php
WPEditorFormInput::setArgs( array $args )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$args` | **array** |  |




---

## WPUtil





* Full name: \tutomvc\wp\utils\WPUtil


### formatPageTitle



```php
WPUtil::formatPageTitle( string $separator = &quot;·&quot; ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$separator` | **string** |  |




---

### formatDate



```php
WPUtil::formatDate(  $date,  $dateFormat = NULL )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$date` | **** |  |
| `$dateFormat` | **** |  |




---



--------
> This document was automatically generated from source code comments on 2017-10-25 using [phpDocumentor](http://www.phpdoc.org/) and [cvuorinen/phpdoc-markdown-public](https://github.com/cvuorinen/phpdoc-markdown-public)
