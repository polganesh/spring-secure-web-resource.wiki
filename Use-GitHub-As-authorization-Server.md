# Code for this use case is tagged as 2_github_authorization_server

# Changes in Application
* Changes in application.properties
add following line in application.properties

```properties
security.oauth2.resource.user-info-uri=https://api.github.com/user
```
* Changes in SpringBootApplication
add @EnableResourceServer annotation

# Changes in PostMan Call
Remove authentication details explained in earlier step <br>
Add Header with key value pair<br>
Key - Authorization <br>
Value - Bearer  token <br>

![](https://github.com/polganesh/wiki-images/blob/master/spring-secure-web-resource/5.jpg)

# Important Notes
* We must send token with prefixing 'Bearer '
* Any value other than valid token will result in unavailability of results
 
