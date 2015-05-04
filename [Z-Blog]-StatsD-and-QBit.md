Setting up QBit / StatsD.

#### Run statsD daemon with docker
```bash
sudo docker run -d \
  --name graphite \
  -p 80:80 \
  -p 2003:2003 \
  -p 8125:8125/udp \
  hopsoft/graphite-statsd

```


Make sure you upgrade to the latest docker. 
I had to update boot2docker and update docker to get the above to work.

#### Update boot2docker


```
boot2docker update

brew upgrade docker

```


I installed docker manually, so to get the latest version  with brew, I had to do this.

```
brew install docker
brew link --overwrite docker
```

#### Run script (OSX/Windows)

```bash
while true
do
   echo -n "example.statsd.counter.changed:$(((RANDOM % 10) + 1))|c" | nc -w 1 -u 192.168.59.103 8125
done

```

http://192.168.59.103/dashboard
