# Setting up a REST Load Balancer

DICOM load balancing is hard/unknown, so the idea is to convert the DICOM requests into HTTP peering REST requests and load balance that with an [nginx](http://nginx.com) reverse proxy.  

Setting it up on a running system:

### 1. Shutdown `archive-forwarder` to freeze the database

Additional nodes do not like trying to talk to a database that is in an inconsistent state relative to the storage partition, so turn on the inputs.  This can have undesirable effects of creating network backlogs on modalities relying on the archive.

```
cirr2$ docker stop archive-forwarder
```

### 2. Create workers

No need to expose ports b/c we won't be communicating with them directly.  Could also remove the DICOM server entirely in the configuration file, but it seems easiest to just reuse the `archive-connect` config. Restart on failure sometimes useful if the database is in a possibly inconsistent state on first startup.

```
$ docker run --name orthanc0 -d --restart on-failure --link db:postgres -v /research/orthanc-connect/orthanc.json:/etc/orthanc/orthanc.json:ro -v /research/orthanc-archive/db:/var/lib/orthanc/db:rw jodogne/orthanc-plugins
$ docker run --name orthanc1 -d --restart on-failure --link db:postgres -v /research/orthanc-connect/orthanc.json:/etc/orthanc/orthanc.json:ro -v /research/orthanc-archive/db:/var/lib/orthanc/db:rw jodogne/orthanc-plugins
$ docker run --name orthanc2 -d --restart on-failure --link db:postgres -v /research/orthanc-connect/orthanc.json:/etc/orthanc/orthanc.json:ro -v /research/orthanc-archive/db:/var/lib/orthanc/db:rw jodogne/orthanc-plugins
$ docker run --name orthanc3 -d --restart on-failure --link db:postgres -v /research/orthanc-connect/orthanc.json:/etc/orthanc/orthanc.json:ro -v /research/orthanc-archive/db:/var/lib/orthanc/db:rw jodogne/orthanc-plugins
$ docker run --name orthanc4 -d --restart on-failure --link db:postgres -v /research/orthanc-connect/orthanc.json:/etc/orthanc/orthanc.json:ro -v /research/orthanc-archive/db:/var/lib/orthanc/db:rw jodogne/orthanc-plugins
```

### 3. Restart `archive-forwarder`

```
cirr2$ docker start archive-forwarder
```

### 4. Create `/research/config/rest-head.conf`

```
events {
  worker_connections  1024;
}

http {
  upstream orthanc {
    server orthanc0:8042;
    server orthanc1:8042;
    server orthanc2:8042;
    server orthanc3:8042;
    server orthanc4:8042;
  }

  server {
    listen 8042;
    location / {
      proxy_pass http://orthanc;
    }
  }
}
```

### 5. Create the REST-Head

```
$ docker run --name rest-head -d --link orthanc0 --link orthanc1 --link orthanc2 -p 4288:8042 -v /research/config/rest-head.conf:/etc/nginx/nginx.conf:ro nginx
```

### 6. Test the REST-Head


### 7. Switch the `archive-router` to point to `rest-head`

Edit `cirr2:/var/lib/orthanc/archive-router/orthanc.json` to put the `cirr1` peer on port 4288.



Should be able to add more workers by turning off the REST-Head, starting up the workers, editing the conf file, and restarting the REST-Head.