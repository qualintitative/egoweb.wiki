Egoweb has various features that ensure data storage and transmission is secure. Most security feature can be configured in
protected/config/main.php.

1. Sensitive survey response data is encrypted in the database. The encryption key and algorithm can be configured in the "securityManager" and "params" sections. 
2. Excessive improper authentication is prevented. After a configured amount of improper logins attempts, an additional captcha check is triggered. "maxLoginAttempts" is configured in the "securityManager" section.
3. Cross Site Request Forgery protection is enabled by defaults. Random CSRF tokens are generated on each application request. "enableCsrfValidation" and "noCsrfValidationRoutes" is configured in the "request" section.
4. Max file size is configured to prevent buffer overflow exploits on file upload. "maxUploadFileSize" is configured in the "params" section.
5. The data layer prevents SQL injections via ORM and prepared statements.
