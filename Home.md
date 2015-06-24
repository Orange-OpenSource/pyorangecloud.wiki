# PyOrangeCloud Documentation

*     Introduction
*     Download, Install & Test
*     Quick Start
*     Reference

## Introduction

 PyOrangeCloud is a python binding (client library) of the Orange Cloud API. The Cloud API allows programmatically to access user data (folders, files) stored on the Orange Cloud. The pyorangecloud python module gives straighforward access to all operations of the API, hiding complexity of token and session management.
In addition to the basic operations provided by the Orange Cloud API it gives some additional facilities like recursive folder traversal and resolution of files identifiers as hierarchical file paths.

For all the details of the data structures returned by the API, the full Cloud API reference is available [here](http://doc-api.orangeadd.com/cloud/v1/cloud.html) and a getting started manual is available [here](http://doc-api.orangeadd.com/gettingstarted/cloud.html).

**Some fundamental design rules of the python binding to the Cloud API**

* When an API operation returns a JSON structure with more than one field the equivalent operation returns the same equivalent structure (a python dictionary). However if an API operation returns a unique field the equivalent python operation will directly return the value of that field.
* Access tokens and session ids are automatically retrieved taken into account the information passed in the constructor. If a session expires a new session id is retrieved, as far as the token remains valid. By default token information is made persistent.
* When something gets wrong in the API, an exception will be raised (PyCloudOrangeError exception or any relevant subclass error). The original API error and message are included in the error information.
* All operations dealing with a file or a folder uses two ways to reference files and folders: using the fileId or folderId as exposed by the API, or using the hierarchical displayable path (foldername/.../subfoldername/filename). The character '@' is used as prefix to characterize use of paths. Indeed using an id rather than a path will be fast since it will not require any path resolution.

## Download, Install & Test

Just download the zip file from this repository. It contains the module itself pyorangecloud.py as well as command line utility pyorangecloud_launcher.py and a sample program pyorangecloud_test.py.
To install, go to directory and execute setup.py. This will copy pyorangecloud.py to your python site so that it is permanently available. Since it is a simple python module you also copy to your work directory and use without installation.

The pyorangecloud module depends on the requests module to perform http requests. Request is an open source delivered under Apache License 2.0 (same than the license of this module). To download and install the request module go to: [http://docs.python-requests.org/](http://docs.python-requests.org/).

**License**

Copyright 2014 Orange

Licensed under the Apache License, Version 2.0 (the “License”); you may not use this file except in compliance with the License. You may obtain a copy of the License at [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)
Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an “AS IS” BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

**Quick Testing in command line**

Open the pyorangecloud_launcher.py in your favorite editor, and edit the configuration variables CLIENT_ID, CLIENT_SECRET, REDIRECT_URI, and if needed edit PROXIES, TOKEN_STORAGE_DEFAULT and PATHS_STORAGE_DEFAULT.
Ensure you have just obtained a fresh authorization code from a user (see url in Obtaining User Consent).

Then launch:
python pyorangecloud_launcher.py -c {userAuthCode} freeservice
    This will display user free space.
python pyorangecloud_launcher.py -c {userAuthCode} listFolder
    This will display user root directory
Pass -d H to get http traces, pass -h to get the list of all commands

You may also want to execute the example program pyorangecloud_test.py which illustrates upload of a file. Edit the configuration variables (same way than pyorangecloud_launcher.py) and then execute it: python pyorangecloud_test.py
The AUTH_CODE may be left blank if your last command was done before one hour (since token validity is one hour) 

## Quick Start

*     Getting available space
*     Listing folder contents
*     Get detailed file information
*     Creating a folder
*     Uploading a file
*     Deleting file
*     Deleting folder


### Obtaining API keys

In order to be able to make calls to the Orange Cloud API using the PyOrangeCloud, you need credentials for your application: they are used by the backend platform to identify your application and thus to allow it to make calls to the Cloud API. You get these credentials when you register your application on the Orange Partner Portal.

* a client identifier: a unique ID provided by the Orange backend server to identify your application
* a client secret: it is used to sign/crypt the requests and must be shared by the client and server
* a redirect url: this is an url you provide. It will be used later on, during the user authentication 
process. It has to be known by the server for security reasons.

At the end of this registration process, you will be provided with:
These three pieces of information will need to be passed to the constructor of the OrangeCloudClient class. 

### Obtaining user consent

To access the user file hierarchy you will need to obtain from him his consent. The procedure to obtain an authentification code follows OAuth 2.0 standard (see oauth tutorial for details).

The URL for obtaining user consent is as follows:
https://api.orange.com/oauth/v2/authorize?prompt=login%20consent&state=orangecloud&redirect_uri=[http:/your/redirect/uri]&response_type=code&client_id=[yourclientid]&scope=openid%20cloud.
Note: The operation getAuthorizeUrl returns this URL using the provided application information.

The authentification code need to be passed to the constructor of the OrangeCloudClient class. The python code will automatically use this code to obtain a valid token and a valid session, and when necessary, refresh the session. Token information is made persistent so that the user consent can be used along the duration of token validity (generally one hour). The authentification code itself is in fact only used once.

WARNING: Before providing its consent, the user is expected to have accepted the terms and condition of Orange Cloud Service. Otherwise session retrieval will fail with CGU_NOT_ACCEPTED error. Invitation to accept CGU is provided each time the user access its cloud home page. 

### OrangeCloudClient constructor

To start operating with the library you need to import the module and instantiate the class OrangeCloudClient passing application keys and authentification code:
    
> from pyorangecloud import OrangeCloudClient

> app = {'clientId':'xxx','clientSecret':'yyyyy',

>        "redirectUri":"http://my:redirect/uri"}

> client = OrangeCloudClient(app,authCode='xxx')

>

The client is ready for usage. Additional parameters may be passed to the constructor.
If you want to track exchanged http data, pass debugFlags='H'. Pass debugFlags='C' for debug specific to this module, or path both for full debug (debugFlags='HC')
If you want provide you own directory path for storing tokens, pass tokenStorage='/my/dir'
If you want to bypass support of token persistence, pass tokenStorage=None (default value is CURRDIR to mean that current directory is used).
If you want provide you own directory for store a cache of folder paths, pass pathsStorage='/my/dir'
If you want to bypass folder path caching, pass pathsStorage=None or pathsStorage="none" (default value is CURRDIR to mean that current directory is used).

The currently used token and the active session id (ssid) may be obtained by calling getAccessToken() and getSessionId(). However, calling these two functions is generally not needed unless the code wants to manage token persistence storage by its own. 

To get the remaining space available for storage, call the freespace operation :

> print("My available space is: %s" % client.freespace())

The call returns a long integer (number of bytes):

> My available space is: 53597116521

### Listing your folders

To list your folder contents, simply call listFolder passing the folderId or no parameters (default root directory assumed in that case).
Here is an example of code displaying subfolder and file names with their file type.

> print("Default folder listing ...")
>
> folderInfo = client.listFolder()
> 
> for f in folderInfo['subfolders']+folderInfo['files']:
> 
>     print (f['name'] + ' ' + f.get('type',''))


Alternatively you may use recursive versions to list folders and files. The operation listAllFolders list all folders and subfolders - recursively - of a given folder and the operation listAllFiles list folders and files. The 'displayable' file path is included in the response.
> client.listAllFiles()

Warning: Your application may have restricted rights when accessing user folders and files. In this case the default directory is not the root directory but the one specific to the application. 

### Retrieving file details

Once you have a list of files, you can get more information about a particular file calling getFileInfo.
The example below is similar to the previous one except that more information is displayed on files.

> print("Default folder listing ...")
> 
> folderInfo = client.listFolder()
> 
> for d in folderInfo['subfolders']:
> 
>     print (d['name'])
> 
> files = folderInfo['files']
> 
> for f in files:
> 
>     details = client.getFileInfo(f['id'])
>
>     print ("%(name)s: type:%(type)s size:%(size)s date:%(creationDate)s" % details)
>
### Downloading a file

To download a file, simply call download operation, passing either the fileId or the download url of the file (obtained as part of the result of getFileInfo) in addition of passing the target directory or taget file path.
> client.downloadFile(fileId,"/my/target/directory-or-file")

### Creating a folder

In order to create a new directory, call createFolder with its name and the parent folder id. It returns the new folder info.
> folderInfo = client.createFolder("myfoldername",myFolderId)

If the request succeeded, you should receive the python disctionary that contains the result of a folder listing of the newly created directory:

### Uploading a file

Uploading a file is straightforward and simply requires the name of the file and the file path. If the mimetype cannot be derived from the file extension you should also pass the mimetype. As a variant of operation call you may pass directly a content (text or binary data) in place of the file path. To distinguish from both cases when passing a file path you should prefix with '@' character.
Below a example of two uploads:
> fileId1 = client.uploadFile("test.txt",folderInfo['id'],"This is my content...","text/plain")
> 
> fileId2 = client.uploadFile("mypicture.jpg",folderInfo['id'],"@/my/file/location/mypicture.jpg")

### Deleting a file

To delete a file, call the deleteFile operation with an fileId or a file path prefixed by '@'.
Below an example:
> client.deleteFile(fileId)

### Deleting a folder

To delete a folder, call the deleteFolder operation with an folderId or a folder path prefixed by '@'.
Below an example:
> client.deleteFolder(folderId)

Warning: all files and subfolders contained inside the folder to be deleted will be deleted as well. 

