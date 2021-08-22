# TCP Webrequests

## Example Request:

`GET /OnlineConfigService.svc/GetOnlineConfig?onlineConfigID=23ad683803a0457cabce83f905811dbc&target=client HTTP/1.1`

`Accept: */*`

`Host: onlineconfigservice.ubi.com`

`Port: 10264`

## Example Reply

`HTTP/1.1 200 OK`

`Cache-Control: private`

`Content-Length: 699`

`Content-Type: application/json; charset=utf-8`

`Server: Microsoft-IIS/7.5`

`X-AspNet-Version: 2.0.50727`

`X-Powered-By: ASP.NET`

`Date: Fri, 01 Nov 2019 14:04:13 GMT`


```javascript
[
    {
       "Name":"SandboxUrl",
       "Values": ["prudp:\/address=127.0.0.1; port=21030"]
    },
    {
       "Name":"SandboxUrlWS",
       "Values":["127.0.0.1:21030"]
    },
    {
       "Name":"uplay_DownloadServiceUrl",
       "Values": ["127.0.0.1\/UplayServices\/UplayFacade\/DownloadServicesRESTXML.svc\/REST\/XML\/?url="]
    },
    {
       "Name":"uplay_DynContentBaseUrl",
       "Values":["127.0.0.1\/u\/Uplay\/"]
    },
    {
       "Name":"uplay_DynContentSecureBaseUrl",
       "Values":["127.0.0.1\/"]
    },
    { 
       "Name":"uplay_LinkappBaseUrl",
       "Values":["127.0.0.1\/u\/Uplay\/Packages\/linkapp\/1.1\/"]
    },
    { 
       "Name":"uplay_PackageBaseUrl",
       "Values":["127.0.0.1\/u\/Uplay\/Packages\/1.0.1\/"]
    },
    {
       "Name":"uplay_WebServiceBaseUrl",
       "Values": ["127.0.0.1\/UplayServices\/UplayFacade\/ProfileServicesFacadeRESTXML.svc\/REST\/"]
    }
]
```
