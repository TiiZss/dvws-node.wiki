
### Introduction

Client-side template injection vulnerabilities arise when applications using a client-side template framework dynamically embed user input in web pages. 

### Details

The welcome page of the DVWS application is vulnerable to CSTI. This can be exploited by creating a user with the following payload.

```
{{'a'.constructor.prototype.charAt=[].join;$eval('x=alert(1)');}}
```


![xmlxss](https://github.com/snoopysecurity/Public/blob/master/dvws/csti.png)

### References

* https://portswigger.net/kb/issues/00200308_client-side-template-injection
