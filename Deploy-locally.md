Joomla :  
1. Download the repo (zip in hosting or git clone <repo_url>)  
2. Extract in /var/www/html or C:\xampp\htdocs  
3. Edit permissions (read/write/execute)  
4. Edit configuration.php :   
`$live_site = 'http://localhost/joomla123`  
`$log_path = '/home/cpcoursegude/public_html/joomla123/logs';`   
`$tmp_path = '/home/cpcoursegude/public_html/joomla123/tmp';`   

or with the corresponding tml/log files in C:\xampp\htdocs  

DB :  
1. Export the DB from the hosting (use phpMyAdmin -> Export) or the exported script in courseguide/scripts repo (might not be up to date)  
2. Locally create DB course_guide_db and a user rootcg / PASSWORD (pass in configuration.php)  
3. Execute mysql -u rootcg -pPASSWORD sugarcrm < EXPORTED_SCRIPT.sql


