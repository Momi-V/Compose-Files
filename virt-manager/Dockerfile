FROM jlesage/baseimage-gui:debian-13-v4

ENV DEBIAN_FRONTEND=noninteractive

RUN mkdir -p /config/log \
 && apt-get update \
 && apt-get install -y --no-install-recommends \
        virt-manager \
        openssh-client \
        dbus-x11 \
        gir1.2-spiceclientgtk-3.0 \
        fonts-dejavu-core \
        ca-certificates \
 && rm -rf /var/lib/apt/lists/*

COPY startapp.sh /startapp.sh
RUN chmod +x /startapp.sh && set-cont-env APP_NAME "virt-manager"
