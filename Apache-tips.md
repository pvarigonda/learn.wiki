### Find out installed version of Apache - redhat
`$/usr/sbin/httpd -v`

### Find out whether CVE is installed on Apache web server
`rpm -q --changelog httpd | grep CVE-2012-0053`