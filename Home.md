# IDPortal Usage

## Cmdlets

### Add-IDPortalObjectSid
This cmdlet is intended to be used to stamp an objectSid on a portal user. The most common use case for this cmdlet is where accounts excluded from the sync process need to logon to the FIM/MIM Portal. This allows you to add that binary value.

`# Example 1 - Load FOO\TJones objectSid into the specified portal entry`

`Add-IDPortalObjectSid -AccountName TJones -Domain FOO -ObjectID c3b3029c-4a8f-4f17-9c35-b9fd1c1b4cc7;`

`# Example 2 - Load FOO\TJones objectSid into the specified portal entry and overwrite a conflicting value`

`Add-IDPortalObjectSid -AccountName TJones -Domain FOO -ObjectID c3b3029c-4a8f-4f17-9c35-b9fd1c1b4cc7 -Confirm $true;`

`# Example 3 - Find the Portal ID for TJones and add the objectSid onto it`

`$tjones = Get-IDPortalObject -Filter "/Person[LastName = 'Jones' and FirstName = 'Thomas']";`

`Add-IDPortalObjectSid -AccountName TJones -Domain FOO -ObjectID $tjones.ObjectID;`

### Get-IDPortalObject
This is the primary cmdlet in this script module. It accepts an XPath `-Filter` and returns all the objects that match that filter. The first time this cmdlet is run against an object type on a system, it will run another cmdlet under the covers to collect schema information for the object. It does this for a few reasons:

1. The Get-IDPortalObject cmdlet returns 'pseudo-live' objects if you store it to a variable. These objects have script methods that allow data to be updated in the portal. In order to prevent needless traffic and type checking against the web service, I check the local schema object file instead to determine if the request should even be sent.
2. The FIM/MIM Portal is a very flexible and dynamic system. In order to leverage the rich data that you can put into it, I wanted to provide a way to attempt to 'keep' up. When the schema is refreshed, it builds a file that will be used to construct all underlying returned objects of that type. In essence, it is an object blue print. 

`# Example 1 - Get all active employees`

`$employees = Get-IDPortalObject -Filter "/Person[EmployeeType = 'Employee' and EmployeeStatus = 'Active']";`

`# Example 2 - Get an object with the AccountName of TJones`

`$tjones = Get-IDPortalObject -Filter "/Person[AccountName = 'TJones']";`

`# Example 3 - Get an object with the AccountName of TJones and only return the attributes that has values`

`$tjones = Get-IDPortalObject -Filter "/Person[AccountName = 'TJones']" -HasValue;`

`# Example 4 - Update the MobilePhone number on TJones`

`$tjones = Get-IDPortalObject -Filter "/Person[AccountName = 'TJones']";`

`$tjones.MobilePhone;`

`$tjones.SetAttribute( 'MobilePhone', '000-000-0000' );`

`$tjones.MobilePhone;`

### Get-IDPortalSchema
This cmdlet is used to build local schema file caches of the objects that are currently present in the portal. If you later make changes to the FIM/MIM portal schema, you will need to re-run this cmdlet per object type to update the files.

`# Example 1 - Refresh the Person schema`

`Get-IDPortalSchema -ObjectType 'Person';`

### New-IDPortalObject
As the name implies, this cmdlet is used to add objects into the portal. This cmdlet is also dependent on the schema files because the cmdlet needs to know that the required attributes are populated before sending to the web service.

### Remove-IDPortalObject
As the name implies, this cmdlet allows you to remove a corresponding FIM/MIM portal object.





