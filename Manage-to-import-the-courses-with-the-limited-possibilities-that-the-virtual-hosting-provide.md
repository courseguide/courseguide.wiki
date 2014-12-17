1. Execute the full_queries.py to create all queries  
2. Execute the mysql_queries.py by using the corresponding files
3. Then mysqldump the tables but only with the id >= THE_ID_COURSES  
 ```
#dump only the new courses all  

mysqldump --where "id >= 20" course_guide_db2 feed_free_votes_domande > feed_free_votes_domande1.sql  
mysqldump --where "id >= 50" course_guide_db2 feed_free_votes_risposte > feed_free_votes_risposte1.sql  
mysqldump --where "id >= 1025" course_guide_db2 feed_modules > feed_modules1.sql   
mysqldump --where "id >= 1025" course_guide_db2 feed_content > feed_content1.sql  
```  
4. Delete the DROP & CREATE TABLE statements in those files and then import them in the DB like that :  
 ```
#import the exported files - you need to delete all DROP and create TABLE queries before executing them  

mysql -u root -p course_guide_db2 < feed_free_votes_domande1.sql
mysql -u root -p course_guide_db2 < feed_free_votes_risposte1.sql
mysql -u root -p course_guide_db2 < feed_modules1.sql
mysql -u root -p course_guide_db2 < feed_content1.sql
```  
 in this sequence

5. If you need to rever the changes, you need to delete each table for those IDs :  
```
#revert inserts postgrad
delete from feed_free_votes_domande where id >= 20;
delete from feed_free_votes_risposte where id >= 50;
delete from feed_modules where id >= 1025;
delete from feed_content where id >= 1025;

#revert undergrad
delete from feed_free_votes_domande where id >= 5020;
delete from feed_free_votes_risposte where id >= 5050;
delete from feed_modules where id >= 9025;
delete from feed_content where id >= 9025;
```


