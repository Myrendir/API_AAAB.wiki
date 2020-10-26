# Welcome on the docker wiki for the API_AAAB

The process who follow, will allow you use the application directly

## First Step
Type this command:
```
git clone git@github.com:Myrendir/API_AAAB.git
```
If you a ssh key or else
```
git clone https://github.com/Myrendir/API_AAAB.git
```

## Second Step
Go in the folder docker/nginx-proxy which is at the root directory with this commands :
```
cd docker/ngninx-proxy
```

## Third Step
Create the docker network and start with this commands:
```
docker network create nginx-proxy
docker-compose up -d
```

## Four Step
Build the docker images, return at the root directory and run this commands:
```
docker-compose build
docker-compose up -d
```

## Five Step
Add the hosts in the file who corespond.
* Go in the directory who contains the file hosts, for Linux the file which is in /etc/hosts and for the Windows, the file which is in C:\\Windows\System32\drivers\etc\hosts
* Enter the text who follow
```
127.0.0.1 api-aaab.com
127.0.0.1 mail.api-aaab.com
127.0.0.1 db.api-aaab.com
127.0.0.1 admin.api-aaab.com
```

Now this application is already !
