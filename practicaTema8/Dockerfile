FROM ubuntu:latest
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y \
    openssh-server python3 sudo systemd systemd-sysv init
RUN mkdir -p /run/sshd
RUN ssh-keygen -A
RUN useradd -m -s /bin/bash deploy && echo "deploy:deploy123" | chpasswd
RUN echo "deploy ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers
RUN systemctl enable ssh
EXPOSE 22
CMD ["/sbin/init"]