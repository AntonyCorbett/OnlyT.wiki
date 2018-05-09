# Introduction

OnlyT contains a built-in web server and offers a simple web API that allows clients to query and control the timer while it's running.

# Description

## Base URI

The base URI is as follows:

```
http://[IP address]:8096/api/v1
```

Please replace "IP address" with the name or IP address of the PC on which OnlyT is running. You must be able to connect to the machine from your client device, e.g. over a WiFi network. If you use an IP address you should ensure that it is a static address on the network (i.e. not subject to change over time).

Note that the port - which defaults to 8096 - is configurable in the OnlyT Settings page. The API version designation allows the interface to be modified in future revisions whilst retaining backwards compatibility. The idea is that if you write client code against a particular version of the API it will still work when subsequent versions are released.

**Getting the Supported API Versions**

You can retrieve the lowest and highest API versions supported by an OnlyT installation by issuing a GET request at the following address:

```
http://[IP address]:8096/api/
```

OnlyT responds with JSON structure in the following format:

```
{
  "lowVersion":[lowest version],
  "highVersion":[highest version]
}
```

The elements are described below

* lowVersion – this is the lowest supported API version. Of course, we will try to retain backwards compatibility with all API versions.
* highVersion – this is the highest supported API version.

You must enable the OnlyT web API (in the Settings page, Programming API section).

The "Web clock" section in the Settings page is used to control a web page served by OnlyT. This can be useful to test connectivity between your mobile device and the OnlyT application. Enable the setting, open a web browser on your client device and navigate to the following clock URI:

```
http://[IP address]:8096/index
```

The web browser should display the time of day. If you then start a timer in OnlyT, the browser should display the timer countdown value.

## Security

OnlyT implements an optional security scheme which, when enabled, requires a code to be passed as a request header or as a query string field. To enable this feature, you must specify a code in the Settings page, Programming API, Code field.

The value can be anything you like and is not restricted to digits. However, if it needs to be entered on a mobile device then you may want to keep it short and use digits.

Please remember that unless communication between your clients and OnlyT is secured using SSL (https) then traffic will be in plain text and the remote access code will be available to a snooper.

If you decide to use a security code, when constructing client-side requests you must either add a header with the key "ApiCode" or pass a query string field named "ApiCode". The value should be as specified above in the OnlyT Settings page. See below for an example of the header:

```
GET /api HTTP/1.1
Host: localhost:8096
ApiCode: 8273
Content-Type: application/json
```

Passing the remote access code by the query string is illustrated below:

```
http://[IP address]:8096/api/v1/timers?ApiCode=8273
```

The following API calls do _not_ require the code:

```
http://[IP address]:8096/api/
http://[IP address]:8096/api/v1/system
```

## System

The system API provides access to some basic OnlyT information and has the following URI:

```
http://[IP address]:8096/api/v1/system
```

There is no need to provide a security code in your request. A GET request sent to the above address returns a single object in the following JSON format:

```
{
    "machineName": "[name of the PC]",
    "accountName": "[name of the windows account]",
    "onlyTVersion": "[OnlyT version number]",
    "apiVersion": {
        "lowVersion": [lowest API version supported],
        "highVersion": [highest API version supported]
    },
    "culture": {
        "name": "[culture name]",
        "isoCode2": "[ISO 2-character language code]",
        "isoCode3": "[ISO 3-character language code]"
    },
    "workingSet": [working set memory in bytes],
    "sessionId": "[OnlyT session Id string]",
    "apiEnabled": [true/false],
    "apiThrottled": [true/false],
    "apiCodeRequired": [true/false]
}
```

The elements are described below:

machineName – NetBIOS name of the machine on which OnlyT is running
accountName – current logged on user account name
onlyTVersion – OnlyT version, e.g. "1.1.0.3"
apiVersion.lowVersion – lowest supported API version
apiVersion.highVersion – highest supported API version
culture.name – name of the current culture, e.g. "en-GB"
culture.isoCode2 – ISO 2 character language code
culture.isoCode3 – ISO 3 character language code
workingSet – the amount of physical memory mapped to the process context (in bytes)
sessionId – a unique identifier that corresponds to an instance of OnlyT. You can use this to determine whether OnlyT has been closed and re-opened since your last request
apiEnabled – a Boolean value indicating whether the timer can be controlled via the API
apiThrottled - a Boolean value indicating whether the API is throttled to guard against spamming (accidental or otherwise)
apiCodeRequired – a Boolean value indicating whether use of the API requires a code.
