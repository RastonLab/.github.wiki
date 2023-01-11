## Setup an EC2 instance using a free tier Ubuntu image

- [Video Tutorial used](https://www.youtube.com/watch?v=z5XiVh6v4uI)
- [Blog guide used](https://medium.com/techfront/step-by-step-visual-guide-on-deploying-a-flask-application-on-aws-ec2-8e3e8b82c4f7)

## Commands I used once a Ubuntu image is created

- [How to install Python 3.8](https://linuxize.com/post/how-to-install-python-3-8-on-ubuntu-18-04/)
- [How to create a venv from Python 3.8](https://stackoverflow.com/questions/70422866/how-to-create-a-venv-with-a-different-python-version)

```
sudo apt-get update && sudo apt-get upgrade

sudo apt install software-properties-common

sudo add-apt-repository ppa:deadsnakes/ppa

sudo apt install python3.8

sudo apt install python3.8-venv

mkdir radis

cd radis

python3.8 -m venv venv

source venv/bin/activate
```

```
vim app.py
```

> Put contents of Flask application into `app.py`

```
pip install Flask

pip install flask-cors

pip install numpy==1.22.3

sudo apt install git

pip install git+https://github.com/radis/radis.git@b853a26b34a0b9b53670062a2214da4d134ec391#egg=radis

# Run to test, Ctrl + C to exit
python app.py

# Run to test, Ctrl + C to exit
gunicorn -b 0.0.0.0:8000 app:app
```

```
sudo vim /etc/systemd/system/radis.service
```

> ```
> [Unit]
> Description=Gunicorn instance for radis app
> After=network.target
> [Service]
> User=ubuntu
> Group=www-data
> WorkingDirectory=/home/ubuntu/radis
> ExecStart=/home/ubuntu/radis/venv/bin/gunicorn -b localhost:8000 --access-logfile /var/log/ftir/access.txt --error-logfile /var/log/ftir/error.txt app:app
> Restart=always
> [Install]
> WantedBy=multi-user.target
> ```

```
sudo systemctl daemon-reload

sudo systemctl start radis

sudo systemctl enable radis

sudo apt-get install nginx

sudo systemctl start nginx

sudo systemctl enable nginx
```

```
sudo vim /etc/nginx/sites-available/default
```

> ```
> upstream flaskradis {
>     server 127.0.0.1:8000;
> }
> ```
>
> ```
> location / {
>     proxy_pass http://flaskradis;
> }
> ```

```
sudo systemctl restart nginx
```

## EC2 Details

- Public IPv4 address: 44.203.44.133
- Public IPv4 DNS: ec2-44-203-44-133.compute-1.amazonaws.com

- [Repository with Flask server](https://github.com/VanFossen/raston-flask/blob/main/app.py)
- [Repository with front end fetch](https://github.com/VanFossen/Virtual-FTIR-Spectrometer/blob/main/src/components/Fetch.jsx#L191)

### Testing in terminal using CURL

This works and returns the expected information

```
curl -X POST ec2-44-203-44-133.compute-1.amazonaws.com/post_json \
    -H "Content-type: application/json" \
    -d "{ \
        \"minWave\" : 1900, \
        \"maxWave\" : 2300, \
        \"molecule\" : \"CO\", \
        \"pressure\" : 0.01, \
        \"resolution\" : 1, \
        \"numScan\" : 1, \
        \"zeroFill\" : 0, \
        \"source\" : 3100, \
        \"beamsplitter\" : \"AR_ZnSe\", \
        \"cellWindow\" : \"CaF2\", \
        \"detector\" : \"MCT\" \
    }"
```

### Testing in console at [http://ec2-44-203-44-133.compute-1.amazonaws.com/](http://ec2-44-203-44-133.compute-1.amazonaws.com/)

This works and returns the expected information.

```
function doIt() {
    let params = {
      minWave: 1900,
      maxWave: 2300,
      molecule: "CO",
      pressure: 0.001,
      resolution: 1,
      numScan: 1,
      zeroFill: 0,
      source: 3100,
      beamsplitter: "AR_ZnSe",
      cellWindow: "CaF2",
      detector: "MCT",
    };

    return fetch(
      "http://ec2-44-203-44-133.compute-1.amazonaws.com/post_json",
      {
        method: "POST",
        mode: "no-cors",
        cache: "no-cache",
        credentials: "same-origin",
        headers: {
          "Content-Type": "application/json",
        },
        redirect: "follow",
        referrerPolicy: "no-referrer",
        body: JSON.stringify({
          minWave: params.minWave,
          maxWave: params.maxWave,
          molecule: params.molecule,
          pressure: params.pressure,
          resolution: params.resolution,
          numScan: params.numScan,
          zeroFill: params.zeroFill,
          source: params.source,
          beamsplitter: params.beamsplitter,
          cellWindow: params.cellWindow,
          detector: params.detector,
        }),
      }
    );
  }

  doIt().then((response) => response.text()).then((data) => console.log(data));
```

###
