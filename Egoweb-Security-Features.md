Egoweb has various safety features to ensure secure data storage & transmission and prevent unauthorized access. EgoWeb has been tested for [OWASP Top 10 Common Web Application Security Vulnerabilities](https://www.owasp.org/index.php/Category:OWASP_Top_Ten_Project) using [OWASP ZAP](https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project). Security vulnerabilities have been addressed including implementation of encryption and secure login procedures. EgoWeb encryption uses Yii’s CPasswordHelper. Database and application can be set up on different servers to enhance security.  Each egoweb server can be set up with a unique encryption key, making the database secure and difficult to decrypt without access to the application server. EgoWeb has been cleared by RAND’s information security department to be installed on public facing RAND servers and should therefore meet most organizations’ standards for software security. 

Egoweb security features include:  
1. All (potentially sensitive) survey response data is encrypted in the database. This includes encryption of all response data and personally identifying information (such as names of alters), as well as user names.   
2. Brute force login attempts are prevented by forcing a captcha image verification input after a certain number of bad logins.    
3. Malicious cross site scripting attacks are prevented by passing a randomly generated token with each request that's validated to ensure it comes from the Egoweb site.  
4. Upload file sizes are limited to prevent crashing the site and gaining malicious access.   
5. Access to (potentially sensitive) survey response data in the web UI requires appropriate role-level access.  
6. API level access requires API key.    

Most security feature are configured in **[app/protected/config/main.php](https://github.com/qualintitative/egoweb/blob/master/app/protected/config/main.php.example)**:  
1. The data encryption key and algorithm are configured in the "securityManager" and "params" sections.   
2. "maxLoginAttempts" is configured in the "securityManager" section.  
3. "enableCsrfValidation" and "noCsrfValidationRoutes" are configured in the "request" section.  
4. "maxUploadFileSize" is configured in the "params" section.   
5. "apiKey" is configured in the "params" section.

Furthermore, SQL injection is prevented via the data layer through ORM and prepared statements.