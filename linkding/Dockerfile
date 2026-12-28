# linkding 1.47.0 (newest) was built on Debian 13.1; pull in Debian security updates.
FROM sissbruecker/linkding:1.47.0@sha256:e35cb50e0581178f245125ffaa909c565416c94c9f22ace305a7d234a4345522
RUN apt-get update && apt-get -y upgrade && rm -rf /var/lib/apt/lists/*
