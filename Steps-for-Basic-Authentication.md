Code for this can be downloaded by cloning Tag 1_Basic_authentication_without_token 
# Add following dependencies,parent,dependency management in pom.xml

```xml
<parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>1.5.6.RELEASE</version>
</parent>
```
At the time of writing this page latest version of spring boot is 1.5.6 hence it is used. You can try higher version if needed.

```xml
<dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-dependencies</artifactId>
				<version>Camden.RELEASE</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
</dependencyManagement>
```
```xml
<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-oauth2</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-security</artifactId>
		</dependency>
	</dependencies>
```

# Rest Controller
Please refer com.gp.UserController from this repository.
It expose /allusers end point.
End points defined in this controller we want to restrict.

# Demo
1. start spring boot application containing 
1. Go to REST client (I prefer POST MAN) 
when i click http://localhost:8081/allusers endpoint from this tool i got following message
![](https://github.com/polganesh/wiki-images/blob/master/spring-secure-web-resource/1.png)
it indicates we are not authorize to access this end point.
 For time being in order to access this end point we will add authentication details available from console in post man.
![](https://github.com/polganesh/wiki-images/blob/master/spring-secure-web-resource/2.png)

when we select Authorization as Basic Auth and provide password available from console then we can able to access this end point.
![](https://github.com/polganesh/wiki-images/blob/master/spring-secure-web-resource/3.jpg)






