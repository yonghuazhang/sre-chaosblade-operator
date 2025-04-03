FROM registry.access.redhat.com/ubi8/ubi-minimal:latest

ENV OPERATOR=/usr/local/bin/chaosblade-operator \
    CHAOSBLADE_HOME=/opt/chaosblade

COPY build/_output/bin/chaosblade-operator /usr/local/bin/
COPY build/bin /usr/local/bin

RUN chmod 777 /usr/local/bin/user_setup
RUN bash -x /usr/local/bin/user_setup

ENTRYPOINT ["/usr/local/bin/entrypoint"]
