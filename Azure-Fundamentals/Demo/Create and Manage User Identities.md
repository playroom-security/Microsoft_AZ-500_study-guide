## Create and Manage User Identities

### Create new user



### Invite Guest User




### Bulk create users

In this demo you will create multiple user identities using the bulk creation operation. This will provide you with identities that can be used for future demos.

Notes about following along:

- Use the CSV template that has been provided for you below
    - Save this file to your computer as a `.csv` file
    - Make the changes below before uploading through the Azure Portal
    - You may use an editor such as notepad, VSCode, or Excel
- Update the User Name (use your custom domain, or .onmicrosoft.com domain)
- Update the Password field to include a secure/random password

```c
version:v1.0,,,,,,,,,,,,,,,, Name [displayName] Required,User name [userPrincipalName] Required,Initial password [passwordProfile] Required,Block sign in (Yes/No) [accountEnabled] Required,First name [givenName],Last name [surname],Job title [jobTitle],Department [department],Usage location [usageLocation],Street address [streetAddress],State or province [state],Country or region [country],Office [physicalDeliveryOfficeName],City [city],ZIP or postal code [postalCode],Office phone [telephoneNumber],Mobile phone [mobile] Homer Smithson,hsmithson@ausemart.com,PASSWORD,No,Homer,Smithson,Safety Inspector,Engineering,Australia,,,Australia,Brisbane,,,, Egwene Albert,Egwene@ausemart.com,PASSWORD,No,Egwene,Albert,Manager,Engineering,Australia,,,Australia,Brisbane,,,, Winter Smith,wsmith@ausemart.com,PASSWORD,No,Winter,Smith,Guard,Security,Australia,,,Australia,Sydney,,,, Lileth Crimson,lcrimson@ausemart.com,PASSWORD,No,Lileth,Crimson,Team Leader,Security,Australia,,,Australia,Sydney,,,, Jack Johns,JJohns@ausemart.com,PASSWORD,No,Jack,Johns,Support,IT,Australia,,,Australia,Melbourne,,,, Summer McFly,SMcFly@ausemart.com,PASSWORD,No,Summer,McFly,Helpdesk Manager,IT,Australia,,,Australia,Melbourne,,,,
```