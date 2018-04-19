## Active Directory

**Chapman Active Directory Services** will be managed through the WordPress plugin [Next Active Directory Integration](https://wordpress.org/plugins/next-active-directory-integration/). This plugin allows **WordPress** to authenticate, authorize, create and update users against Microsoft Active Directory. 

Chapman users can log in with their **Chapman Network ID** on the staging server `https://chappress-staging.chapman.edu/`.

The plugin is not modified and contains the original source code. It is located at the symlink source: `/content/plugins/next-active-directory-integration`. **Updates can be run** as per usual standards.

**Log Path:** /wp-content/plugins/next-active-directory-integration/logs/debug.log


### Configuration

**Plugin Requirements**
- Next ADI Version: 2.0.14
- PHP >= 5.6
- LDAP support
- OpenSSL Support for TLS (recommended)

These **requirements** should already be default in the staging server.

**Plugin Settings**

**Domain controllers:** bind.chapman.edu  
**Port:** 636  
**Use encryption:** LDAPS  
**Base DN:** dc=chapman,dc=edu  
**Service account username:** smcbind400@chapman.edu  
**Password:** (Ask IS&T or team member)

**Features**
- **Automatic user Creation**: users will be created in your WordPress instance after they have successful authenticated.
- **Automatic user synchronization**: After a successful login a users WordPress profile will be automatically synchronized with his Active Directory account.
- **Automatically update user description**: Automatically updates the description of users after login and for newly created users
- **Set local password on first successful login**: The first time a user successfully logs in his local password will be equated with the password he used to authenticate against the Active Directory.
- **Password reset**: Users can change and reset their local WordPress password.
- **Sync to AD**: Synchronize WordPress profiles back to Active Directory.
- **Enable sync to WordPress**: Allows NADI to sync users from the Active Directory to the WordPress database.
