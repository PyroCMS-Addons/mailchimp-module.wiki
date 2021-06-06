## Sync All Libraries `mailchimp:sync all`
After you have installed the Mailchimp module, you may want to sync all libraries from Mailchimp. This is a single (once-off) sync. You can perform each action individually or run this command to download all data.
It can also be useful if you feel that after a period of time that some of your data is out of sync, but that should rarely occur.


`php artisan mailchimp:sync all`


## Display User Details `mailchimp:schedule`
Start the Scheduler, every (x) hours, the system will poll Mailchimp for changes. This can be used in conjunction with the Mailchimp Webhooks to ensure that changes are fully in-sync. If your network connection is down to Mailchimp, and the Webhook does not take affect on a user, the scheduler routinely checking for sync issues will ensure that your users are up to-date.

`php artisan mailchimp:schedule`



## Display User Details `mailchimp:user`
This can be useful for debugging, or checking out additional details on sync of a specific subscriber, if you omit the list-is, all records for that email will appear.
To check out a subscriber record, use the following command

`php artisan mailchimp:user subscriber@email.com abcdefghij`

#### Output
```
User Model           : 67
   Email             : subscriber@email.com
   Remote ID (hash)  : ace2a2084f387ab72dfc1fa8a9747c36
   Web ID            : 123456789
   List ID           : abcdefghij
   LST CHANGED (L)   : 2021-06-05 09:16:17
   LST CHANGED (R)   : 2021-06-05 09:16:17
   SYNC TS           : 2021-06-06 01:16:33
   SAVE TS           : 2021-06-06 01:16:33
---- end ---
```
The `(R)` and `(L)` signify Remote and Local [timestamps] so you can see if the record is in-sync.
Additionally, the fields `SYNC TS` and `SAVE TS` refer to the Local time the record was last Synchronized and Last Saved, these two fields ideally should be the same.

```
   LST CHANGED (L)   : 2021-06-05 09:16:17

   LST CHANGED (R)   : 2021-06-05 09:16:17
```


## All Available Commands

What                       | Command                                   | Status
-------------------------- | ---------------------------------------   | -------------------------------
Starts the Task Scheduler  | `php artisan mailchimp:schedule`          |   Working
Display User Details       | `php artisan mailchimp:user`              |   Working
Sync All Libraries         | `php artisan mailchimp:sync all`          |   Working
Sync Audiences             | `php artisan mailchimp:sync audiences`    |   Working
Sync Automations           | `php artisan mailchimp:sync automations`  |   Working
Sync Subscribers           | `php artisan mailchimp:sync subscribers`  |   Working




## All Commands

What                       | Command                                   | Status
-------------------------- | ---------------------------------------   | -------------------------------
Starts the Task Scheduler  | `php artisan mailchimp:schedule`          |   Working
Starts the Task Scheduler  | `php artisan mailchimp:schedule start`    |   `In Development`
Stops the Task Scheduler   | `php artisan mailchimp:schedule stop`     |   `In Development`
Display User Details       | `php artisan mailchimp:user`              |   Working
Sync All Libraries         | `php artisan mailchimp:sync all`          |   Working
Merge All Downstream       | `php artisan mailchimp:sync push-all`     |   `In Development`
Merge All Upstream         | `php artisan mailchimp:sync pull-all`     |   `In Development`
Sync Audiences             | `php artisan mailchimp:sync audiences`    |   Working
Sync Automations           | `php artisan mailchimp:sync automations`  |   Working
Sync Subscribers           | `php artisan mailchimp:sync subscribers`  |   Working
