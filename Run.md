# Start the server

To start the server, get into the folder and open a terminal.

Type:
```
python3 -B main.py
```

> The option `-B` avoid the generation of all `__pycache__/`

# Edit configuration

To set the  connection for a database or a SMTP sender, you have to edit the `.conf` file.

Take care to keep the json format correct and keep all key name same.


## Configure database

For now, the Framework only insert data, and do not create table or database.

Please create database and tables. 

❗ Keep the same fields between tabels and Models (see TODO)

## Configure SMTP

If you want to send mail with you app, for now you can send with a smtp server.

Edite credential in `.conf` file, and keep the same port, instead of the default SSL port for SMTP (python specification ssl port)

