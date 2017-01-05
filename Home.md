# R language and RStudio

* Using R and RStudio behind a proxy
1) Close R and RStudio
2) Create one file named .Renviron in user home or in "MyDocuments" for windows (the file must be saved where .Rhistory is too)
The content of this file is:
options(internet.info = 0)
http_proxy=http://my-proxy-server/
http_proxy_user=username:password

2) Check the news configuratio typing in R cosole (or RStudio Sys.getenv("http_proxy")).
If everything is all right you will see your proxy configuration

3) In RStudio, go to Tools > Global Options... > Packages > Uncheck - "Use Internet Explorer library/proxy for HTTP."

 4) Reopen R or RSTudio
