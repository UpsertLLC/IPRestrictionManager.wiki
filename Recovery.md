# Recovering When Locked Out
Should a situation occur where you are unable to authenticate, you can use the section below to regain access to the system. 

## On-Site

### Option 1 - Database Update
If you have database access, you can run the following database query to disable all restrictions:
```
UPDATE configs SET value = 'Disabled' WHERE category = 'upsert_IPRestrictionManager' AND name = 'status';
```

### Option 2 - File Change
If you have file system access, modify the function `validateUser` in `./modules/upsert_IPRestrictions/upsert_IPRestrictions.php` to return true before the validation logic:
```
public static function validateUser(string $userId, string $platform, string $ip)
{
    return true;
    ...
}
```

## Sugar cloud
If you are On-Demand, you will need to submit a support ticket by logging into https://portal.sugarondemand.com/. Please describe the issue you are experiencing, reference the IP Restriction Manager, and provide a link to this documentation along with the database update query.
