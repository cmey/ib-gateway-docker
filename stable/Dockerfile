##############################################################################
# Setup Stage: install apps
#
# This is a dedicated stage so that donwload archives don't end up on
# production image and consume unnecessary space.
##############################################################################

# hadolint global ignore=DL3008,DL4006
# cmey: base image pinned by digest
FROM ubuntu:26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd AS setup

ENV IB_GATEWAY_VERSION=10.50.1j
ENV IB_GATEWAY_CHANNEL=stable
ENV IBC_VERSION=3.24.2
ARG DEBIAN_FRONTEND=noninteractive
# cmey: the installer and IBC are pinned by SHA-256 written HERE, not fetched next to the file.
# The installer is tried straight from IBKR first (only works while IBKR still serves this version
# as "stable"), then from the gnzsnz mirror. Whatever the source, the hash below must match.
ARG IB_GATEWAY_SHA256_X64="a4cccf173fbe0cc7c02d3c62914694d61e79856f68ec2adbe31e7a7a23aa173e"
ARG IB_GATEWAY_SHA256_ARM="04273cbcb0b36f673d6d226cb8bea97278c01c7199f4628ee84c22d3af57300f"
ARG IB_GATEWAY_IBKR_BASE="https://download2.interactivebrokers.com/installers/ibgateway/stable-standalone"
ARG IB_GATEWAY_REPO="https://github.com/gnzsnz/ib-gateway-docker"
ARG IBC_SHA256="cc097ca1dfa75413a5fbe02e4743050af15f3308eb6a97c769b3cff9850c80c5"
ARG IBC_FILE="IBCLinux-${IBC_VERSION}.zip"
ARG IBC_REPO="https://github.com/IbcAlpha/IBC"
ARG IBC_URL="${IBC_REPO}/releases/download/${IBC_VERSION}/${IBC_FILE}"

WORKDIR /tmp/setup

# Prepare system
RUN apt-get update -y && \
  apt-get install --no-install-recommends --yes \
  curl ca-certificates unzip && \
  apt-get clean && \
  rm -rf /var/lib/apt/lists/* && \
  case "$(uname -m)" in \
    x86_64) ARCH="x64" ; IB_GATEWAY_SHA256="${IB_GATEWAY_SHA256_X64}" ;; \
    aarch64) ARCH="arm" ; IB_GATEWAY_SHA256="${IB_GATEWAY_SHA256_ARM}" ;; \
    *) echo "cmey: unsupported architecture $(uname -m)" ; exit 1 ;; \
  esac && \
  IB_GATEWAY_FILE="ibgateway-${IB_GATEWAY_VERSION}-standalone-linux-${ARCH}.sh" && \
  IB_GATEWAY_IBKR_URL="${IB_GATEWAY_IBKR_BASE}/ibgateway-stable-standalone-linux-${ARCH}.sh" && \
  IB_GATEWAY_MIRROR_URL="${IB_GATEWAY_REPO}/releases/download/ibgateway-${IB_GATEWAY_CHANNEL}%40${IB_GATEWAY_VERSION}/${IB_GATEWAY_FILE}" && \
  echo "${IB_GATEWAY_SHA256}  ${IB_GATEWAY_FILE}" > "${IB_GATEWAY_FILE}.sha256" && \
  if curl -fsSL -o "${IB_GATEWAY_FILE}" "${IB_GATEWAY_IBKR_URL}" && sha256sum --check "${IB_GATEWAY_FILE}.sha256" ; then \
    echo "cmey: IB Gateway installer from IBKR matches the pinned SHA-256" ; \
  else \
    echo "cmey: IBKR download unreachable or a different version, using the mirror (pinned SHA-256 still enforced)" && \
    curl -fsSL -o "${IB_GATEWAY_FILE}" "${IB_GATEWAY_MIRROR_URL}" && \
    sha256sum --check "${IB_GATEWAY_FILE}.sha256" ; \
  fi && \
  chmod a+x "./${IB_GATEWAY_FILE}" && \
  "./${IB_GATEWAY_FILE}" -q -dir "/root/Jts/ibgateway/${IB_GATEWAY_VERSION}" && \
  if [ -d "/root/Jts/ibgateway/${IB_GATEWAY_VERSION}/jre" ]; then \
    echo "/home/ibgateway/Jts/ibgateway/${IB_GATEWAY_VERSION}/jre" > "/root/Jts/ibgateway/${IB_GATEWAY_VERSION}/.install4j/inst_jre.cfg" ; \
  fi && \
  # Install IBC
  curl -fsSOL "${IBC_URL}" && \
  echo "${IBC_SHA256}  ${IBC_FILE}" | sha256sum --check && \
  mkdir /root/ibc && \
  unzip "./${IBC_FILE}" -d /root/ibc && \
  chmod -R u+x /root/ibc/*.sh && \
  chmod -R u+x /root/ibc/scripts/*.sh

COPY ./config/ibgateway/jts.ini.tmpl /root/Jts/jts.ini.tmpl
COPY ./config/ibc/config.ini.tmpl /root/ibc/config.ini.tmpl

# Copy scripts
COPY ./scripts /root/scripts

##############################################################################
# Build Stage: build production image
##############################################################################

FROM ubuntu:26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd

ENV IB_GATEWAY_VERSION=10.50.1j
# IB Gateway user constants
ARG USER_ID="${USER_ID:-1000}"
ARG USER_GID="${USER_GID:-1000}"
# IBC env vars
ENV HOME=/home/ibgateway
ENV TWS_MAJOR_VRSN=${IB_GATEWAY_VERSION}
ENV TWS_PATH=${HOME}/Jts
ENV TWS_INI=jts.ini
ENV TWS_INI_TMPL=${TWS_INI}.tmpl
ENV IBC_PATH=${HOME}/ibc
ENV IBC_INI=${HOME}/ibc/config.ini
ENV IBC_INI_TMPL=${IBC_INI}.tmpl
ENV SCRIPT_PATH=${HOME}/scripts
ENV GATEWAY_OR_TWS=gateway
ARG DEBIAN_FRONTEND=noninteractive
# Copy files
COPY --from=setup /usr/local/ /usr/local/
COPY --chown=${USER_ID}:${USER_GID} --from=setup /root/ ${HOME}

# Prepare system
RUN apt-get update -y && \
  apt-get upgrade -y && \
  apt-get install --no-install-recommends --yes \
  gettext-base socat xvfb x11vnc sshpass openssh-client telnet ca-certificates \
  libatk-bridge2.0-0 libatk1.0-0 libatspi2.0-0 libc6 libcairo2 libcups2 libdbus-1-3 \
  libdrm2 libexpat1 libgbm1 libglib2.0-0 libgtk-3-0 libnspr4 libnss3 libpango-1.0-0 \
  libx11-6 libxcb1 libxcomposite1 libxdamage1 libxext6 libxfixes3 libxkbcommon0 \
  libxrandr2 fonts-liberation libasound2t64 libxtst6 xdg-utils && \
  apt-get clean && \
  rm -rf /var/lib/apt/lists/* && \
  if id ubuntu; then \
    userdel -rf ubuntu \
  ;fi && \
  groupadd --gid ${USER_GID} ibgateway && \
  useradd -ms /bin/bash --uid ${USER_ID} --gid ${USER_GID} ibgateway && \
  chmod a+x ${SCRIPT_PATH}/*.sh && \
  mkdir -p /tmp/.X11-unix && chmod 1777 /tmp/.X11-unix

USER ${USER_ID}:${USER_GID}
WORKDIR ${HOME}

# Start run script
CMD ["/home/ibgateway/scripts/run.sh"]

LABEL org.opencontainers.image.source=https://github.com/cmey/ib-gateway-docker
LABEL org.opencontainers.image.url=https://github.com/cmey/ib-gateway-docker/pkgs/container/ib-gateway
LABEL org.opencontainers.image.description="Docker image with IB Gateway and IBC "
LABEL org.opencontainers.image.licenses="Apache License Version 2.0"
LABEL org.opencontainers.image.version=${IB_GATEWAY_VERSION}-stable
