The configuration for http basic or digest auth can be accessed [here](https://github.com/7a/owtf/blob/master/profiles/general/default.cfg)

The default configuration for auth looks like this
```
# ************************* HTTP AUTH Options *****************************#
# If multiple sites are to be provided, seperate them using comma ','
# To enable http auth for a url like http://testsite.net:8080/something, add 'testsite.net:8080'
HTTP_AUTH_HOST: None
HTTP_AUTH_USERNAME: None
HTTP_AUTH_PASSWORD: None
# basic (or) digest
HTTP_AUTH_MODE: basic
```

Now if you wish to apply 
**http://username1:password1@testapp1.com:80/** & **http://username2:password2@testapp2.com:8080/**
then then config should look like this

```
# ************************* HTTP AUTH Options *****************************#
# If multiple sites are to be provided, seperate them using comma ','
# To enable http auth for a url like http://testsite.net:8080/something, add 'testsite.net:8080'
HTTP_AUTH_HOST: testapp1.com:80,testapp2.com:8080
HTTP_AUTH_USERNAME: username1,username2
HTTP_AUTH_PASSWORD: password1,password2
# basic (or) digest
HTTP_AUTH_MODE: basic,basic
```