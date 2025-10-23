FROM ubuntu:latest

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y gnupg curl netcat-openbsd && \
    curl -fsSL https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc | gpg --dearmor | tee /usr/share/keyrings/deb.torproject.org-keyring.gpg >/dev/null && \
    printf "deb     [signed-by=/usr/share/keyrings/deb.torproject.org-keyring.gpg] https://deb.torproject.org/torproject.org trixie main\ndeb-src [signed-by=/usr/share/keyrings/deb.torproject.org-keyring.gpg] https://deb.torproject.org/torproject.org trixie main\ndeb     [signed-by=/usr/share/keyrings/deb.torproject.org-keyring.gpg] https://deb.torproject.org/torproject.org tor-experimental-trixie main\ndeb-src [signed-by=/usr/share/keyrings/deb.torproject.org-keyring.gpg] https://deb.torproject.org/torproject.org tor-experimental-trixie main\n" > /etc/apt/sources.list.d/tor.list

RUN apt-get update && \
    apt-get install -y tor nyx deb.torproject.org-keyring

#RUN printf "SOCKSPort 127.0.0.1:9020\nControlPort 127.0.0.1:9021\nLog notice stderr\nDataDirectory /tor\nHiddenServiceDir /var/lib/tor/ssh_service/\nHiddenServicePort 9022 127.0.0.1:9022\n" > /etc/tor/torrc

CMD ["/usr/sbin/tor"]
