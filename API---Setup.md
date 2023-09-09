## Config

### Requirements
- MSSQL-Server/Instance (you can specify the connection string) and import the schema from home-db.sql.
- .NET Core 7.0.x and ASP.NET Core 7.0.x are both required!

### ``config.json``

```json
{
  "host": "http://localhost:5250",
  "use_webhook": false,
  "webhook_url": null,
  "health_check_timer_interval": "00:00:05",
  "remove_inactive_gui_clients": "00:10:00",
  "remove_inactive_clients": "00:03:00",
  "acquire_new_screenshot": "12:00:00",
  "remove_old_screenshots": "1.00:00:00",
  "storage_warning_percentage": 10,
  "battery_warning_percentage": 10
}
```
- The default configuration is already working, you don't need to modify it, if you're using the same port (localhost)
- This configuration requires a reverse proxy (see https://docs.microsoft.com/en-US/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-7.0)   
But you can also use ``http://0.0.0.0:5250`` otherwise!

## Setup
1. Locate your ``dotnet`` installation (.NET Core 7.0.x and ASP.NET Core 7.0.x are both required!)
2. Create a service file at ``/etc/systemd/system/homeapi.service``:

```
[Unit]
Description=HomeAPI Service

[Service]
WorkingDirectory=/media/server/Server/andy/home
ExecStart=/usr/bin/dotnet /media/server/Server/andy/home/Home.API.dll
Restart=always
# Restart service after 10 seconds if the dotnet service crashes:
RestartSec=10
SyslogIdentifier=homeapi
User=root

[Install]
WantedBy=multi-user.target
```
- Make sure your pathes are correctly setuped!
3. Enable service: ``sudo systemctl enable homeapi.service``
4. Start service: ``sudo systemctl start homeapi.service``

- You can also maintain the service with ``sudo service homeapi status``!