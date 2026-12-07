FROM alpine:3.25 AS wsdd2-build

ARG IMAGE_TAG=1.0.0
ARG WSDD2_COMMIT=85f926b0d53138e3ddb22595757eacf3ea0b4415

RUN apk upgrade
RUN apk add binutils gcc make build-base readline-dev openssl-dev ncurses-dev make gnu-libiconv zlib-dev musl-dev linux-headers git

WORKDIR /usr/src
RUN git init wsdd2 && \
    cd wsdd2 && \
    git fetch --depth=1 https://github.com/antrv/wsdd2.git "$WSDD2_COMMIT" && \
    git checkout --detach FETCH_HEAD && \
    make

FROM alpine:3.25

RUN apk upgrade --no-cache

COPY --from=wsdd2-build /usr/src/wsdd2/wsdd2 /usr/sbin

EXPOSE 5335/tcp 5335/udp

ENTRYPOINT ["sh", "-c", "exec /usr/sbin/wsdd2 -H \"${MACHINENAME:-SERVER}\" -N \"${MACHINENAME:-SERVER}\" -G \"${WORKGROUP:-WORKGROUP}\""]
