#docker build -t rocky9cudaroot63612 .
#docker tag rocky9cudaroot63612:latest kamilskwarczynski/nukamil:rocky9cudaroot63612
#docker push kamilskwarczynski/nukamil:rocky9cudaroot63612

########################################
# Stage 0: Shared base (compilers + devel libs + Python 3.12)
# Used by BOTH the ROOT build and the final image, so library versions
# (e.g. libarrow) can never drift between the two stages.
########################################
FROM nvidia/cuda:12.6.2-cudnn-devel-rockylinux9 AS base

RUN dnf -y install --setopt=install_weak_deps=False --nodocs \
        dnf-plugins-core ca-certificates epel-release && \
    dnf config-manager --set-enabled crb && \
    dnf -y install --setopt=install_weak_deps=False --nodocs \
        `# toolchain` \
        gcc gcc-c++ gcc-gfortran cmake make git perl pkgconf-pkg-config wget \
        `# basic utilities needed by builds` \
        which findutils tar gzip xz unzip \
        `# python` \
        python3.12 python3.12-devel python3.12-numpy python3.12-pip \
        `# compression / crypto / core libs` \
        openssl-devel bzip2-devel zlib-devel xz-devel libxml2-devel libuuid-devel sqlite-devel \
        `# math / science` \
        fftw-devel gsl-devel libarrow-devel \
        `# graphics / fonts / X11` \
        libX11-devel libXext-devel libXpm-devel libXft-devel \
        freetype-devel mesa-libGL-devel libpng-devel libjpeg-turbo-devel && \
    dnf clean all && rm -rf /var/cache/dnf

########################################
# Stage 1: Build ROOT against Python 3.12
########################################
FROM base AS root-builder

ARG ROOT_VERSION=v6-36-12
ARG NCORES=16

RUN git clone --depth 1 --branch ${ROOT_VERSION} \
        https://github.com/root-project/root.git /tmp/root-src && \
    mkdir /tmp/root-build

WORKDIR /tmp/root-build

RUN cmake /tmp/root-src \
        -DCMAKE_CXX_STANDARD=17 \
        -Dminuit2_omp=OFF \
        -Darrow=ON \
        -Dclad=OFF \
        -Dmathmore=ON \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/opt/root/${ROOT_VERSION}/ \
        -Droot7=OFF \
        -DPython3_EXECUTABLE=/usr/bin/python3.12 && \
    make -j${NCORES} && make install

# Slim the install: drop tutorials, strip symbols
RUN rm -rf /opt/root/${ROOT_VERSION}/tutorials && \
    find /opt/root/${ROOT_VERSION} -type f \
        \( -name '*.so' -o -name '*.so.*' -o -path '*/bin/*' \) \
        -exec strip --strip-unneeded {} + 2>/dev/null || true

########################################
# Stage 2: Final image (CUDA devel + ROOT + comfort tools)
########################################
FROM base AS final

ARG ROOT_VERSION=v6-36-12
# Python packages from pip
ARG PIP_PACKAGES="pyyaml matplotlib pyarrow ipython"

RUN dnf -y install --setopt=install_weak_deps=False --nodocs \
        `# shell utilities` \
        bash-completion less nano openssh-clients procps-ng tmux vim-minimal htop rsync file \
        `# debugging` \
        gdb && \
    python3.12 -m pip install --no-cache-dir ${PIP_PACKAGES} && \
    ln -sf /usr/bin/python3.12 /usr/local/bin/python3 && \
    ln -sf /usr/bin/python3.12 /usr/local/bin/python && \
    ln -sf /usr/bin/pip3.12   /usr/local/bin/pip3 && \
    ln -sf /usr/bin/pip3.12   /usr/local/bin/pip && \
    python3.12 -m pip completion --bash > /etc/bash_completion.d/pip && \
    dnf clean all && rm -rf /var/cache/dnf /root/.cache

# copy ROOT
COPY --from=root-builder /opt/root/${ROOT_VERSION} /opt/root/${ROOT_VERSION}

# environment (LD_LIBRARY_PATH keeps the CUDA image's own entries)
ENV SHELL=/bin/bash
ENV ROOTSYS=/opt/root/${ROOT_VERSION}
ENV PATH=${ROOTSYS}/bin:${PATH}
ENV LD_LIBRARY_PATH=${ROOTSYS}/lib:${ROOTSYS}/lib/root:${LD_LIBRARY_PATH}
ENV PYTHONPATH=${ROOTSYS}/lib:${ROOTSYS}/lib/root
ENV Vdt_ROOT=${ROOTSYS}

SHELL ["/bin/bash", "-c"]

# interactive shells get bash completion and the ROOT environment automatically
RUN echo '[ -f /usr/share/bash-completion/bash_completion ] && source /usr/share/bash-completion/bash_completion' >> /etc/bashrc && \
    echo "source ${ROOTSYS}/bin/thisroot.sh" >> /etc/bashrc

# verify toolchain and catch any missing runtime libs
RUN source ${ROOTSYS}/bin/thisroot.sh && \
    root-config --version && \
    nvcc --version | tail -n 2 && \
    python3 --version && \
    pip --version && \
    python3 -c "import ROOT; print(ROOT.gROOT.GetVersion())" && \
    ( for f in $(find ${ROOTSYS}/lib -name '*.so*'); do \
          ldd "$f" 2>/dev/null | grep "not found" | sed "s|^|MISSING in $f:|"; \
      done | tee /tmp/missing.txt; \
      test ! -s /tmp/missing.txt ) && \
    rm -f /tmp/missing.txt

CMD ["/bin/bash"]
