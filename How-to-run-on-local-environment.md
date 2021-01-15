1. Execute the following command: 

    `pipenv shell`

2. You have to set up follow environmetal valuables:

    - APP_SETTINGS
    - DATABASE_URL
    - MAIL_USERNAME
    - MAIL_PASSWORD

    For example,

    - APP_SETTINGS = "config.DevelopmentConfig"
    - DATABASE_URL= "postgres://username:password@localhost/dbname"
    - MAIL_USERNAME = "username@gmail.com"
    - MAIL_PASSWORD = "password"

3. Execute the following command:

    `flask run`