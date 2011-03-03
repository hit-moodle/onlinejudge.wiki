_If you have any question, just edit the page and leave question here. Somebody will answer it later._

## Why pending forever?
1. Check whether the judge daemon is running. The process's name should be php or php.exe
1. If the daemon quits by itself, check your PHP log (default to syslog or Windows NT events log) for detail error messages.

## What the difference between sandbox and ideone.com?

OJ currently supports two kinds of judge engine: sandbox and ideone.com. The following table describes the difference.

<table>
  <tr>
    <th>Judge</th>
    <th>Supported OSes</th>
    <th>Internet</th>
    <th>Speed</th>
    <th>Languages</th>
    <th>Limits</th>
    <th>Safe</th>
  </tr>
  <tr>
    <td>sandbox</td>
    <td>Linux only</td>
    <td>Not required</td>
    <td>Depends on your server load. Normally faster than ideone.com</td>
    <td>C/C++ only</td>
    <td>No</td>
    <td>Yes, but it depends on the sandbox</td>
  </tr>
  <tr>
    <td>ideone.com</td>
    <td>Linux & Windows</td>
    <td>Required</td>
    <td>Depends on the internet conection and ideone.com's load.</td>
    <td>40+</td>
    <td>1000 submissions/month</td>
    <td>Sure, no submissions will be executed on your server</td>
  </tr>
</table>

## What the difference between Linux and Windows for OJ

Since the developers are using Linux, OJ supports Linux better. We did only a few testings under Windows.

And, Windows doesn't support all the features we provide.