# Security Headers
## HTTP Security Headers: 5 Headers You Must Implement on Your Site

### X-XSS-Protection

{

if X-XSS-Protection exists - we need to check if the parameter value is:

0 #(XSS filter disabled)

1 #(XSS filter enabled and sanitized the page if attack detected)

1;mode=block #(XSS filter enabled and prevented rendering the page if attack detected)

1;report=http://example.com/report_URI #(XSS filter enabled and reported the violation if attack detected)

}

* > Apache HTTP ServerAdd the following entry in httpd.conf of your Apache webserver                                                                     

Header set X-XSS-Protection "1; mode=block"

*>  NginxAdd the following in nginx.conf under http block                                                                                      

`add_header X-XSS-Protection "1; mode=block";`

HTTP Strict Transport Security (HTST)

Redirect HTTP requests to HTTPS

{

if  Strict-Transport-Security exists we need to make sure the parameter value is containing:

max-age=<> #(Duration (in seconds) to tell a browser that requests are available only over HTTPS.)

includeSubDomains #(The configuration is valid for the subdomain as well.) 

preload #(Use if you would like your domain to be included in the HSTS preload list)

}

Apache HTTP Server                                                                                                                                               You can implement HSTS in Apache by adding the following entry in httpd.conf file

Header set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"

Nginx

To configure HSTS in Nginx, add the next entry in nginx.conf under server (SSL) directive

add_header Strict-Transport-Security 'max-age=31536000; includeSubDomains; preload';

### X-Frame-Options

Use the X-Frame-Options header to prevent Clickjacking vulnerability on your website. By implementing this header, you instruct the browser not to embed your web page in frame/iframe.

{

if X-Frame-Options exist, check if the parameter value is equal to ‘DENY'

SAMEORIGIN  #(Frame/iframe of content is only allowed from the same site origin.) 

DENY #(Prevent any domain to embed your content using frame/iframe.) 

ALLOW-FROM #(Allow framing the content only on a particular URI.)

}

Apache                                                                                                                                                                      Add the following line in httpd.conf and restart the webserver to verify the results.

Header always append X-Frame-Options DENY

Nginx                                                                                                                                                                       Add the following in nginx.conf under server directive/block.

add_header X-Frame-Options “DENY”;

### X-Content-Type-Options

if X-Content-Type-Options exist we need to check if the parameter value is equal to “nosniff”

Apache                                                                                                                                                                           You can do this by adding the below line in httpd.conf file

Header set X-Content-Type-Options nosniff

Nginx                                                                                                                                                                     Add the following line in nginx.conf file under server block.

add_header X-Content-Type-Options nosniff;

      

### HTTP Public Key Pinning

Minimize the man-in-the-middle attacks risk by pinning certificate.{

if public-key-pins-report-only exist, we need to make sure the parameter value will containing:

report-uri=”url” #(Report to the specified URL if pin validation fails. This is optional.)

pin-sha256=”sha256key” #(Specify the pins here)

max-age= #(Browser to remember the time in seconds that site is accessible only using one of the pinned keys.)

IncludeSubDomains #(This is applicable to a subdomain as well.)

}

public-key-pins-report-only:max-age=500; pin-sha256="WoiWRyIOVNa9ihaBciRSC7XHjliYS9VwUGOIud4PB18="; pin-sha256="r/mIkG3eEpVdm+u/ko/cwxzOMo1bk4TyHIlByibiA5E="; pin-sha256="q4PO2G2cbkZhZ82+JgmRUyGMoAeozA+BSXVXQWB8XWQ="; report-uri=http://reports.fb.com/hpkp/

### Content Security Policy

if Content-Security-Policy exists, we need to check if the parameter value containing:

{

default-src  #(Load everything from a defined source)

script-src #(Load only scripts from a defined source)

}

Apache

Get the following added in httpd.conf file and restart the webserver to get effective.

Header set Content-Security-Policy "default-src 'self';"

Nginx

Add the following in the server block in nginx.conf file

add_header Content-Security-Policy "default-src 'self';";