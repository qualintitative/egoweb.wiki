Egoweb has various safety features to ensure secure data storage & transmission and prevent unauthorized access. Egoweb security features include:  
1. All (potentially sensitive) survey response data is encrypted in the database.  
2. Brute force login attempts are prevented by forcing a captcha image verification input after a certain number of bad logins.    
3. Malicious cross site scripting attacks are prevented by passing a randomly generated token with each request that's validated to ensure it comes from the Egoweb site.  
4. Upload file sizes are limited to prevent crashing the site and gaining malicious access.   
5. Access to (potentially sensitive) survey response data in the web UI requires appropriate role-level access.  
6. API level access requires API key.    

Most security feature are configured in **protected/config/main.php**:  
1. The data encryption key and algorithm are configured in the "securityManager" and "params" sections.   
2. "maxLoginAttempts" is configured in the "securityManager" section.  
3. "enableCsrfValidation" and "noCsrfValidationRoutes" are configured in the "request" section.  
4. "maxUploadFileSize" is configured in the "params" section.   
5. "apiKey" is configured in the "params" section.

Furthermore, SQL injection is prevented via the data layer through ORM and prepared statements.
