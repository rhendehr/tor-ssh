FROM ubuntu:latest

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y openssh-server && \
    mkdir -p /run/sshd

EXPOSE 9022

CMD ["/usr/sbin/sshd", "-D", "-e", "-p", "9022", "-o", "passwordauthentication=no"]
