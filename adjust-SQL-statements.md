If you are getting errors refering to the SQL statements.
You have to adjust the project.mml in the openstreetmaps-carto repository.
You have to make sure that every SQL query processes the data about valid_since and valid until.<br>
## For example <br>
(SELECT **valid_since, valid_until,** $otherSelects FROM $table WHERE **valid_since <= '{{ date.strftime('%Y-%m-%d') }}' AND valid_until >= '{{ date.strftime('%Y-%m-%d') }}' AND (**$oldWheres **)** <br>

The **Bold** things are added.



