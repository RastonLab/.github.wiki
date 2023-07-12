# How to serve Flask application with Gunicorn and Nginx

## How to install Nginx

[Nginx](https://www.nginx.com/resources/glossary/nginx/) is a popular web server that we will use to host our Flask application.

The following is a tutorial from Digital Ocean on setting up Nginx (only the first two steps are needed):

- https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-22-04

The following are the commands I used:

```
sudo apt install nginx
```

```
sudo ufw allow 'Nginx HTTP'
```

> Output should look like:
>
> ```
> Status: active
>
> To                         Action      From
> --                         ------      ----
> OpenSSH                    ALLOW       Anywhere
> Nginx HTTP                 ALLOW       Anywhere
> OpenSSH (v6)               ALLOW       Anywhere (v6)
> Nginx HTTP (v6)            ALLOW       Anywhere (v6)
> ```

---

## How to setup Flask application

The following is a tutorial from Digital Ocean on setting up hosting for a Flask application:

- https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-22-04#step-1-installing-the-components-from-the-ubuntu-repositories

The following are the commands I used:

```
sudo apt update
sudo apt install python3-pip python3-dev build-essential libssl-dev libffi-dev python3-setuptools
```

```
sudo apt install python3-venv
```

```
git clone https://github.com/RastonLab/Virtual-FTIR-Functions.git
```

```
cd ~/Virtual-FTIR-Functions
```

```
./scripts/virtual_environment.sh
```

```
source venv/bin/activate
```

```
sudo ufw allow 5000
```

```
python app.py
```

> **Note**: The command above should output something similar to the following:
>
> ```
> * Serving Flask app "myproject" (lazy loading)
>  * Environment: production
>    WARNING: Do not use the development server in a production environment.
>    Use a production WSGI server instead.
>  * Debug mode: off
>  * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
> ```
>
> Now test the connection using the instance's IP address: `http://your_server_ip:5000`

```
cd ~/Virtual-FTIR-Functions
gunicorn --bind 0.0.0.0:5000 wsgi:app
```

> **Note**: The command above should output something similar to the following:
>
> ```
> [2020-05-20 14:13:00 +0000] [46419] [INFO] Starting gunicorn 20.0.4
> [2020-05-20 14:13:00 +0000] [46419] [INFO] Listening at: http://0.0.0.0:5000 (46419)
> [2020-05-20 14:13:00 +0000] [46419] [INFO] Using worker: sync
> [2020-05-20 14:13:00 +0000] [46421] [INFO] Booting worker with pid: 46421
> ```
>
> Now test the connection using the instance's IP address: `http://your_server_ip:5000`

```
deactivate
```

```
sudo vim /etc/systemd/system/Virtual-FTIR-Functions.service
```

> **Note**: Enter the following in `Virtual-FTIR-Functions.service`:
>
> ```
> [Unit]
> Description=Gunicorn instance to serve Virtual-FTIR-Functions
> After=network.target
>
> [Service]
> User=nick
> Group=www-data
> WorkingDirectory=/home/nick/Virtual-FTIR-Functions
> Environment="PATH=/home/nick/Virtual-FTIR-Functions/venv/bin"
> ExecStart=/home/nick/Virtual-FTIR-Functions/venv/bin/gunicorn --workers 3 --bind unix:Virtual-FTIR-Functions.sock -m 007 wsgi:app
> Restart=always
>
> [Install]
> WantedBy=multi-user.target
> ```

```
sudo systemctl start Virtual-FTIR-Functions
sudo systemctl enable Virtual-FTIR-Functions
```

```
sudo systemctl status Virtual-FTIR-Functions
```

> **Note**: The command above should output something similar to the following:
>
> ```
> ● myproject.service - Gunicorn instance to serve myproject
>      Loaded: loaded (/etc/systemd/system/myproject.service; enabled; vendor preset: enabled)
>      Active: active (running) since Tue 2022-05-10 19:40:41 UTC; 9s ago
>    Main PID: 17300 (gunicorn)
>       Tasks: 4 (limit: 2327)
>      Memory: 56.0M
>         CPU: 514ms
>      CGroup: /system.slice/myproject.service
>              ├─17300 /home/sammy/myproject/myprojectenv/bin/python3 /home/sammy/myproject/myprojectenv/bin/gunicorn --workers 3 --bind unix:myproject.sock -m 007 wsgi:app
>              ├─17301 /home/sammy/myproject/myprojectenv/bin/python3 /home/sammy/myproject/myprojectenv/bin/gunicorn --workers 3 --bind unix:myproject.sock -m 007 wsgi:app
>              ├─17302 /home/sammy/myproject/myprojectenv/bin/python3 /home/sammy/myproject/myprojectenv/bin/gunicorn --workers 3 --bind unix:myproject.sock -m 007 wsgi:app
>              └─17303 /home/sammy/myproject/myprojectenv/bin/python3 /home/sammy/myproject/myprojectenv/bin/gunicorn --workers 3 --bind unix:myproject.sock -m 007 wsgi:app
>
> May 10 19:40:41 r systemd[1]: Started Gunicorn instance to serve myproject.
> . . .
> ```

```
sudo vim /etc/nginx/sites-available/Virtual-FTIR-Functions
```

> **Note**: Enter the following in `Virtual-FTIR-Functions`:
>
> ```
> server {
>     listen 80;
>     server_name api.ftir.rastonlab.org;
>
>     location / {
>         include proxy_params;
>         proxy_pass http://unix:/home/nick/Virtual-FTIR-Functions/Virtual-FTIR-Functions.sock;
>     }
> }
> ```

```
sudo ln -s /etc/nginx/sites-available/Virtual-FTIR-Functions /etc/nginx/sites-enabled
```

```
sudo nginx -t
```

> **Note**: The command above should output something similar to the following:
>
> ```
> nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
> nginx: configuration file /etc/nginx/nginx.conf test is successful
> ```

```
sudo systemctl restart nginx
```

```
sudo ufw delete allow 5000
sudo ufw allow 'Nginx Full'
```

```
sudo chmod 755 /home/nick
```

> Now test the connection using the instance's domain name: `http://your_domain`

```
sudo apt install python3-certbot-nginx
```

```
sudo certbot --nginx -d api.ftir.rastonlab.org
```

> **Note**: The command above should output something similar to the following:
>
> ```
> IMPORTANT NOTES:
> - Congratulations! Your certificate and chain have been saved at:
>   /etc/letsencrypt/live/your_domain/fullchain.pem
>   Your key file has been saved at:
>   /etc/letsencrypt/live/your_domain/privkey.pem
>   Your cert will expire on 2020-08-18. To obtain a new or tweaked
>   version of this certificate in the future, simply run certbot again
>   with the "certonly" option. To non-interactively renew _all_ of
>   your certificates, run "certbot renew"
> - Your account credentials have been saved in your Certbot
>   configuration directory at /etc/letsencrypt. You should make a
>   secure backup of this folder now. This configuration directory will
>   also contain certificates and private keys obtained by Certbot so
>   making regular backups of this folder is ideal.
> - If you like Certbot, please consider supporting our work by:
>
>   Donating to ISRG / Let's Encrypt: https://letsencrypt.org/donate
>   Donating to EFF: https://eff.org/donate-le
> ```

```
sudo ufw delete allow 'Nginx HTTP'
```

> Now test the connection using the instance's domain name: `https://your_domain`
