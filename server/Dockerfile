FROM node:20-trixie AS proxybuilder

WORKDIR /server/proxy
COPY server/proxy/ .

RUN npm install


FROM debian:trixie AS serverbuilder

RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    libcurl4-openssl-dev \
    unzip \
    pkg-config && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /server

COPY game/ /game/
COPY server/ .

RUN chmod +x build.sh && ./build.sh


FROM node:20-trixie AS runner

RUN apt-get update && apt-get install -y \
    libcurl4 \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*

COPY --from=proxybuilder /server/proxy /proxy

COPY --from=serverbuilder /server/build/Release /server
COPY --from=serverbuilder /server/entrypoint.sh /server/entrypoint.sh

WORKDIR /server

VOLUME ["/server/baseq3"]

EXPOSE 27961
EXPOSE 27960/udp

ENTRYPOINT ["./entrypoint.sh"]
CMD ["+set", "dedicated", "2", "+set", "sv_pure", "1", "+set", "sv_allowDownload", "1", "+set", "net_ip", "0.0.0.0", "+set", "sv_dlrate", "0", "+set", "com_hunkMegs", "256", "+exec", "autoexec.cfg"]
