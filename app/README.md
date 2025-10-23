# prom

An example of how to publish metrics for Prometheus.

## Usage

Run:

```sh
go run main.go
```

and test it!

```sh
curl http://localhost:2112/ping
curl http://localhost:2112/metrics
```

## Build

```sh
bin/build.sh
```

## Push

```sh
bin/push.sh
```
