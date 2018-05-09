# Introduction

OnlyT contains a built-in web server and offers a simple web API that allows clients to query and control the timer while it's running.

# Description

## Base URI

The base URI is as follows:

http://[IP address]:8096/api/v1

Please replace "IP address" with the name or IP address of the PC on which OnlyT is running. You must be able to connect to the machine from your client device, e.g. over a WiFi network. If you use an IP address you should ensure that it is a static address on the network (i.e. not subject to change over time).

Note that the port - which defaults to 8096 - is configurable in the OnlyT Settings page. The API version designation allows the interface to be modified in future revisions whilst retaining backwards compatibility. The idea is that if you write client code against a particular version of the API it will still work when subsequent versions are released.

**Getting the Supported API Versions**

You can retrieve the lowest and highest API versions supported by an OnlyT installation by issuing a GET request at the following address:

http://[IP address]:8096/api/

OnlyT responds with JSON structure in the following format:

`{`
  `"lowVersion":[lowest version],`
  `"highVersion":[highest version]`
`}`

The elements are described below

* lowVersion – this is the lowest supported API version. Of course, we will try to retain backwards compatibility with all API versions.

* highVersion – this is the highest supported API version.

You must enable the OnlyT web API (in the Settings page, Programming API section).
