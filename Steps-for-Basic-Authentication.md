# Add following dependencies in pom.xml

`<parent>`
 `<groupId>org.springframework.boot</groupId>`
 `<artifactId>spring-boot-starter-parent</artifactId>`
 `<version>1.5.6.RELEASE</version>`
`</parent>`

At the time of writing this page latest version of spring boot is 1.5.6 hence it is used. You can try higher version if needed.

`<dependencyManagement>`
		`<dependencies>`
			`<dependency>`
				`<groupId>org.springframework.cloud</groupId>`
				`<artifactId>spring-cloud-dependencies</artifactId>`
				`<version>Camden.RELEASE</version>`
				`<type>pom</type>`
				`<scope>import</scope>`
			`</dependency>`
		`</dependencies>`
	`</dependencyManagement>`

`<dependency>`
`<groupId>org.springframework.boot</groupId>`
`<artifactId>spring-boot-starter-web</artifactId>`
`</dependency>`

`<dependency>`
`<groupId>org.springframework.cloud</groupId>`
`<artifactId>spring-cloud-starter-oauth2</artifactId>`
`</dependency>`
`<dependency>`
`<groupId>org.springframework.cloud</groupId>`
`<artifactId>spring-cloud-starter-security</artifactId>`
`</dependency>`

# We have added Rest Controller in our application
please refer com.gp.UserController from this repository
it expose /allusers end point



