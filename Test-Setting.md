### Activate BasicAuthentication for Testing

For testing, you can use/activate BasicAuthentication, see Spring XML configuration file for testing at ```/full/src/test/resources/test-config.xml```. BasicAuthentication uses a dummy UserDao allowing all users to be authenticated users. UserDao can be extended, for instance by connecting it to a user table in a database and checking username and password for authentication. 

	<bean id="basic_auth"
		class="de.ids_mannheim.korap.authentication.BasicAuthentication" />
		
	<util:list id="kustvakt_authproviders"
		value-type="de.ids_mannheim.korap.interfaces.AuthenticationIface">
		<ref bean="basic_auth" />
		...
	</util:list>
