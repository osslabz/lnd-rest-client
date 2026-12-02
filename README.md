# LND REST Client

[![License](https://img.shields.io/github/license/osslabz/lnd-rest-client)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/osslabz/lnd-rest-client/build-on-push.yml?branch=dev&label=build&logo=git)](https://github.com/osslabz/lnd-rest-client/actions/workflows/build-on-push.yml)
[![Release](https://img.shields.io/github/actions/workflow/status/osslabz/lnd-rest-client/release.yml?branch=dev&label=release&logo=semanticrelease)](https://github.com/osslabz/lnd-rest-client/actions/workflows/release.yml)
[![Maven Central](https://img.shields.io/maven-central/v/net.osslabz/lnd-rest-client?label=Maven%20Central)](https://central.sonatype.com/artifact/net.osslabz/lnd-rest-client)

Java client for the [Lightning Network Daemon (LND)](https://github.com/lightningnetwork/lnd) REST API, generated from its
[swagger definition](https://lightning.engineering/api-docs/api/lnd/). It talks plain HTTP/1.1, where LND's gRPC API needs HTTP/2.

If you prefer gRPC, have a look at [LightningJ](https://www.lightningj.org/).

## Installation

Requires Java 17 or later.

```xml
<dependency>
    <groupId>net.osslabz</groupId>
    <artifactId>lnd-rest-client</artifactId>
    <version>1.0.2</version>
</dependency>
```

### Snapshots

Every push to `dev` publishes the next version as a `-SNAPSHOT` to Central's snapshot repository. Maven doesn't
search that repository by default, so a build that wants a snapshot declares it:

```xml
<repositories>
    <repository>
        <id>central-snapshots</id>
        <url>https://central.sonatype.com/repository/maven-snapshots/</url>
        <releases>
            <enabled>false</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```

## Usage

```java
import java.nio.file.Path;
import net.osslabz.lnd.ApiException;
import net.osslabz.lnd.LndApiClient;
import net.osslabz.lnd.dto.LnrpcNetworkInfo;

public class Example {

    public static void main(String[] args) throws ApiException {
        String lndHost = "localhost";
        int lndPort = 8080;

        String lndCertPath = Path.of(System.getProperty("user.home"), ".lnd", "tls.cert").toString();
        String lndMacaroonPath = Path.of(System.getProperty("user.home"), ".lnd", "data", "chain", "bitcoin", "mainnet", "readonly.macaroon").toString();

        LndApiClient lndApiClient = new LndApiClient(lndHost, lndPort, lndCertPath, lndMacaroonPath, true);

        LnrpcNetworkInfo networkInfo = lndApiClient.getLightningApi().getNetworkInfo();

        System.out.println("network info: " + networkInfo);
    }
}
```

## Logging

The library logs through slf4j-api and ships no binding; the application adds one.
With `debug` set to `true`, OkHttp logs every request and response in full through `java.util.logging`. The macaroon
header shows up as `██` there.

## License

Apache License 2.0, see [LICENSE](LICENSE).
