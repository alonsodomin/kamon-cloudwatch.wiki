Akka http metrics are missing in cloudwatch.

Here's an example from the prometheus reporter when published to prometheus.

span_processing_time_seconds_bucket{component="akka.http.server",error="false",http_method="DELETE",http_status_code="401",instance="service:8080",job="service",le="0.25",operation="/api/v1/configuration/{}",span_kind="server"}


span_processing_time_seconds_bucket{component="akka.http.server",error="false",http_method="GET",http_status_code="200",instance="service:8080",job="service",le="0.025",operation="/api/v1/template/type/{}",span_kind="server"}

Here's the corresponding kamon config

```
kamon.instrumentation.akka.http {
  server {
    tracing {
      enabled = yes
      span-metrics = on
    }
  }

  client {
    tracing {
      enabled = yes
      span-metrics = on
    }
  }

  server.tracing.tags {
    url = span
    method = metric
    status-code = metric

    from-context {
      requestID = span
    }
  }

  client.tracing.tags {
    url = span
    method = metric
    status-code = metric

    from-context {
      requestID = span
    }
  }

  server.metrics {
    enabled = yes
  }

}
```
