# KEEPALIVE option

Use this option to extend the life of your session. 

## Step 1:

Set the following in your env file

```ini
KEEPALIVE=YES
```

## Step 2:

In your web application call this url at different times during the session.

```html
{APPHOST}:{APPPORT}/(APPNAME}/keepAlive

Example:

http://localhost:8080/viyaapp/keepAlive

```

This is also set in the LOGONPAYLOAD object with a key of keepAlive.
